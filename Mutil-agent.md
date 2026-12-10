# Motor Claim Intake: a Multi-Agent Flow (POC)

A proof of concept that takes the files of one motor insurance claim (six ID card sides and some vehicle photos) and turns them into a checked claim file and a draft assessment.

Nine small agents do the work. Each agent has one job and its own tool or model. [LangGraph](https://github.com/langchain-ai/langgraph) connects them and does the routing.

> This is a POC. The repository holds code only: no documents, no keys and no trained models. You bring your own (see [Setup](#setup)).

## What happens to a claim

1. Every file is checked: is it blank, does it look AI-generated, is it a duplicate?
2. A small Keras model decides: vehicle photo or document.
3. Vehicle photos go to Gemini, which returns a damage report as JSON.
4. Documents go to a PyTorch classifier that names the card type (one of six), then to the Azure model trained for that card, which returns the fields.
5. Everything is merged into one claim file. MongoDB is searched for past claims of the same vehicle.
6. The claim file is turned into short text facts and stored in a vector index (RAG).
7. A local LLM (Qwen on Ollama) writes a six-line assessment from the retrieved facts and answers follow-up questions.

## Architecture

```mermaid
flowchart TD
    IN["Claim folder<br/>6 card sides + vehicle photos"] --> A1

    subgraph FILE["FILE GRAPH: runs once per file"]
        A1["1 Forensic agent<br/>blank? AI-generated? pHash"]
        A2{"2 Gate agent<br/>Keras MobileNetV2"}
        A3["3 Damage agent<br/>Gemini"]
        A4{"4 Document type agent<br/>PyTorch DINOv2 + linear head"}
        A5["5 Extraction agent<br/>1 of 6 Azure models"]
        RJ["Reject<br/>blank or unknown"]
        A1 -->|not blank| A2
        A1 -->|blank| RJ
        A2 -->|vehicle| A3
        A2 -->|document| A4
        A4 -->|known card| A5
        A4 -->|unknown| RJ
    end

    subgraph CLAIM["CLAIM GRAPH: runs once per claim"]
        A6["6 Collect agent<br/>merge + flags"]
        A7["7 History agent<br/>MongoDB"]
        A8["8 RAG agent<br/>fastembed + FAISS"]
        A9["9 Assistant agent<br/>Qwen on Ollama"]
        A6 --> A7 --> A8 --> A9
    end

    A3 --> A6
    A5 --> A6
    RJ --> A6
    A9 --> OUT["Assessment + answers to questions"]
```

The same flow as text:

```
files (6 card sides + vehicle photos)
   |
   |   FILE GRAPH   (runs once for every file)
   v
[1 forensic]   blank? AI-generated? perceptual hash      Hugging Face detector + imagehash
   |
[2 gate]       vehicle photo or document?                Keras (MobileNetV2)
   |
   |-- vehicle ----> [3 damage]    damage report         Gemini
   |
   |-- document ---> [4 doc_type]  which of 6 cards?     PyTorch (DINOv2 + linear head)
                          |
                     [5 extract]   fields of that card   one of 6 Azure Document Intelligence models
   |
   |   CLAIM GRAPH  (runs once for the whole claim)
   v
[6 collect]    merge everything into one claim file, add flags
[7 history]    is this vehicle already in MongoDB?
[8 rag]        claim file -> facts -> vector index       fastembed + FAISS
[9 assistant]  writes the assessment, answers questions  Qwen on Ollama
```

### Why two graphs

| Graph | Runs | Shape | Reason |
|---|---|---|---|
| File graph | once per file | branching | each file takes its own path (vehicle or document, accepted or rejected) |
| Claim graph | once per claim | straight line | these steps need all files together |

The first agent of the claim graph (`intake_agent`) sends every file through the file graph and collects the results. Keeping the two apart means one file can be run alone for testing, and the state of one file stays small.

## The agents

| # | Agent | Job | Technology | Adds to the state |
|---|---|---|---|---|
| 1 | `forensic_agent` | blank page, AI-generated score, perceptual hash | Hugging Face `transformers`, NumPy, `imagehash` | `forensic` |
| 2 | `gate_agent` | vehicle photo or document | Keras 3 on TensorFlow, MobileNetV2 | `kind` |
| 3 | `damage_agent` | damage report for a vehicle photo | Gemini (`google-genai`), Pydantic schema | `damage` |
| 4 | `doc_type_agent` | which of the six cards | PyTorch, DINOv2 + linear head | `doc_type` |
| 5 | `extract_agent` | fields of that card | Azure AI Document Intelligence, six custom models | `fields` |
| - | `reject_agent` | ends the path for a blank or unknown file | plain Python | `status` |
| 6 | `collect_agent` | merge all files, add flags | plain Python, `imagehash` | `claim` |
| 7 | `history_agent` | past claims of this vehicle | MongoDB (`pymongo`) | `history` |
| 8 | `rag_agent` | facts and vector index | `fastembed`, FAISS | `facts`, `index` |
| 9 | `assistant_agent` | assessment and answers | Qwen 2.5 Coder 3B on Ollama | `assessment` |

Only two of the nine agents call an LLM (3 and 9). The others are small classic models, API calls or plain code. "Agent" here means: a unit with one job that reads the shared state, uses its own tool, and writes its result back.

## How the orchestration works (LangGraph)

**State.** A `TypedDict` that travels from agent to agent. An agent returns only the keys it wants to add, and LangGraph merges them into the state.

```python
class FileState(TypedDict, total=False):
    path: str
    forensic: dict                 # agent 1
    kind: str                      # agent 2: vehicle / document
    damage: dict                   # agent 3
    doc_type: str                  # agent 4
    fields: dict                   # agent 5
    status: str                    # ok / rejected
    log: Annotated[list, add]      # reducer: new lines are appended, not replaced

class ClaimState(TypedDict, total=False):
    files: list                    # input: file paths
    results: list                  # one finished FileState per file
    claim: dict                    # agent 6: {"documents": {...}, "damage": [...], "flags": [...]}
    history: list                  # agent 7: rows from MongoDB
    facts: list                    # agent 8: text lines
    index: object                  # agent 8: FAISS index
    assessment: str                # agent 9
    log: Annotated[list, add]
```

**Nodes.** Every agent is a plain function `agent(state) -> dict`, added with `add_node`.

**Routing.** Three small functions read the state and return the name of the next agent. They are attached with `add_conditional_edges`.

| After | Condition | Next agent |
|---|---|---|
| `forensic_agent` | image is blank | `reject_agent` |
| | otherwise | `gate_agent` |
| `gate_agent` | `kind == "vehicle"` | `damage_agent` |
| | otherwise | `doc_type_agent` |
| `doc_type_agent` | confidence below the reject threshold | `reject_agent` |
| | otherwise | `extract_agent` |

**Log.** Every agent appends one line to `log`, so the path of each file can be read after the run.

## Technology, stage by stage

### 1. Forensic agent

Three cheap checks before any paid API is called:

- **Blank page:** the image is turned to grayscale; if more than 99% of the pixels are brighter than 240, it is blank and the file is rejected.
- **AI-generated score:** an image-classification model from the Hugging Face Hub (`Smogy/SMOGY-Ai-images-detector`, labels `artificial` / `human`) run with the `transformers` pipeline. A score of 0.90 or more adds a flag. It does not stop the flow.
- **Perceptual hash:** `imagehash.phash` gives a 64-bit fingerprint that stays almost the same when an image is resized or re-saved. The collect agent compares the fingerprints of all files; fewer than 5 different bits means duplicate.

### 2. Gate agent (Keras, transfer learning)

A binary classifier: vehicle photo (1) or document (0).

- **Backbone:** MobileNetV2 pre-trained on ImageNet, frozen (2,257,984 parameters, none trained).
- **New part:** global average pooling and one `Dense(1, sigmoid)` layer (1,281 trainable parameters).
- **Input:** resized to 96 x 96, pixels rescaled from 0..255 to -1..1 inside the model.
- **Training:** up to 200 card images and 200 car photos, 80/20 split, Adam, binary cross-entropy, 3 epochs. About 30 seconds on a CPU.

The script trains it on the first run and saves `vehicle_or_document.keras`. Later runs load the file.

Why this design: the two classes look very different, so a frozen backbone and one new layer are enough, and it needs no GPU.

### 3. Damage agent (Gemini)

The photo is sent to Gemini with the `google-genai` SDK. The answer is forced into a fixed JSON shape with a Pydantic schema (`response_schema`), so the next agents never parse free text:

```python
class DamagedPart(BaseModel):
    part: str
    damage: str
    severity: str          # minor / moderate / severe

class DamageReport(BaseModel):
    vehicle: str
    damaged_parts: list[DamagedPart]
    overall_severity: str
    summary: str
```

`temperature=0`, and the client retries up to 4 times when the service is busy.

### 4. Document type agent (PyTorch)

Names the card: `driving_front`, `driving_back`, `resident_front`, `resident_back`, `vehicle_front` or `vehicle_back`.

- **Backbone:** DINOv2 base (a Vision Transformer trained without labels). The first output token is the image embedding: 768 numbers, scaled to length 1.
- **Head:** a logistic regression trained on those embeddings. Only its weight matrix (6 x 768) and bias are used, as a linear layer in torch: `softmax(embedding @ W.T + B)`.
- **Reject:** if the best probability is below the threshold saved with the head, the type is `unknown` and the file is rejected.

Why this design: the backbone is not trained at all, so a few hundred labelled images are enough for the head, and one image takes well under a second on a CPU.

The head is not in this repository. The script expects a `joblib` file with this content:

```python
{"clf": LogisticRegression, "class_names": [six names], "reject_threshold": 0.54}
```

### 5. Extraction agent (Azure AI Document Intelligence)

One Azure resource, six custom extraction models: one per card type. The routing is a dictionary:

```python
AZURE_MODELS = {"driving_front": ..., "driving_back": ..., "resident_front": ...,
                "resident_back": ..., "vehicle_front": ..., "vehicle_back": ...}
```

`begin_analyze_document(model_id, body=image_bytes)` returns the fields that model was trained to find, by name (for example `Traffic plate number` on the vehicle licence front, `Chassis number` on the back).

Why one model per card: each card side has its own layout and field list, and a small model per layout is easier to train and to check than one model for all six.

### 6. Collect agent

Plain Python. It merges the results of all files into one claim file and adds flags:

- a file was rejected
- a file looks AI-generated
- two files are duplicates
- one of the six card sides is missing

### 7. History agent (MongoDB)

Searches the collection `motor_insurance.historical_claims` for the plate number or the chassis number read from the vehicle licence (`$or` query, exact match). A row looks like this (made-up values):

```json
{"claim_id": "POC-1001", "vehicle_number": "A 12345", "chassis_number": "JN1TESTCHASSIS001",
 "claim_date": "2025-11-03", "claim_type": "Accident", "claim_amount": 4200,
 "claim_status": "Approved", "damage_details": {"rear_bumper": "Dented", "tail_light": "Broken"}}
```

### 8. RAG agent (fastembed + FAISS)

Everything known about the claim becomes short text lines called facts: card fields, damage, past claims, flags and the business rules. Examples (made-up values):

```
Rule: a vehicle with two or more past claims must be reviewed by a senior assessor.
vehicle_back card | Chassis number: JN1TESTCHASSIS001
damage in photo_1.jpg | front bumper: cracked and dented (moderate)
past claim POC-1002 | date 2026-06-20 | Accident | amount 9800 | Approved | parts claimed: front bumper Damaged, headlight Broken
flag | none: no forensic flags and no missing documents
```

- **Embeddings:** `paraphrase-multilingual-MiniLM-L12-v2` through `fastembed` (ONNX Runtime, CPU). Each fact becomes 384 numbers. The model is multilingual because card values can be Arabic or English.
- **Index:** FAISS `IndexFlatIP`, an exact search. The vectors are scaled to length 1, so the inner product is the cosine similarity.
- **Retrieval:** the question is embedded the same way and the 6 closest facts are returned.

A claim has about 50 facts, so an exact index is enough. The same code works with a larger index type when the fact store grows.

### 9. Assistant agent (Qwen on Ollama)

A local model (`qwen2.5-coder:3b`) served by Ollama and called through its OpenAI-compatible endpoint with the `openai` client. Changing two settings (`OLLAMA_URL`, `OLLAMA_MODEL`) points it at any other OpenAI-compatible model.

- **Assessment:** the agent runs four small searches on the index (customer and vehicle, damage, past claims, flags and rules), joins the facts it gets back, and asks Qwen for exactly six lines: Customer, Vehicle, Damage, History, Flags, Recommendation.
- **Questions:** `ask(final, question)` retrieves the 6 closest facts and answers from them only.
- **Prompt order:** the question is placed before the facts. With the facts first, this small model answered a test question wrongly even though the right fact was in the prompt.

## Setup

Tested with Python 3.11 on a Windows laptop without a GPU.

```
pip install langgraph tensorflow keras torch transformers pillow imagehash numpy scikit-learn joblib google-genai pydantic azure-ai-documentintelligence pymongo fastembed faiss-cpu openai python-dotenv
ollama pull qwen2.5-coder:3b
```

| Package | Version used |
|---|---|
| langgraph | 0.5.4 |
| tensorflow / keras | 2.21.0 / 3.15.1 |
| torch / transformers | 2.7.0 / 4.52.4 |
| google-genai | 3.6.1 |
| azure-ai-documentintelligence | 1.0.2 |
| pymongo | 4.20.2 |
| fastembed / faiss-cpu | 0.8.0 / 1.11.0 |
| openai | 1.82.0 |

### What you need to bring

| Item | Used by | Where it goes |
|---|---|---|
| Azure Document Intelligence resource with six custom models | agent 5 | names in `.env` |
| Gemini API key | agent 3 | `.env` |
| Trained head for the document classifier (`joblib`, format above) | agent 4 | `DOC_CLASSIFIER` in `.env` |
| A folder of card images and a folder of car photos | agent 2, first run only | `GATE_DOCS_DIR`, `GATE_CARS_DIR` in `.env` |
| MongoDB with the `historical_claims` collection | agent 7 | `MONGODB_URI` in `.env` |
| Ollama running locally | agent 9 | default `http://localhost:11434/v1` |
| The claim files (jpg / png) | all | `samples/` folder |

### The `.env` file

Create it next to the script. It is listed in `.gitignore` and must never be committed.

```
AZURE_ENDPOINT=https://<your-resource>.cognitiveservices.azure.com/
AZURE_KEY=<your-key>
DRIVING_FRONT_MODEL=<model-id>
DRIVING_BACK_MODEL=<model-id>
RESIDENCE_FRONT_MODEL=<model-id>
RESIDENCE_BACK_MODEL=<model-id>
VEHICLE_FRONT_MODEL=<model-id>
VEHICLE_BACK_MODEL=<model-id>
GEMINI_KEY=<your-key>
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/
DOC_CLASSIFIER=<path to the joblib file>
GATE_DOCS_DIR=<folder with card images>
GATE_CARS_DIR=<folder with car photos>
```

Optional: `SAMPLES_DIR`, `DINO_MODEL` (default `facebook/dinov2-base`), `GEMINI_MODEL`, `OLLAMA_URL`, `OLLAMA_MODEL`, `HF_HUB_OFFLINE=1` when the Hugging Face models are already downloaded.

### Run

```
python claim_intake_flow.py                                           run the whole flow on the samples folder
python claim_intake_flow.py "Was the front bumper claimed before?"    run it, then answer the question
python claim_intake_flow.py seed                                      add two made-up past claims for the sample vehicle
```

`seed` reads the plate and chassis number from the sample vehicle licence and writes two practice rows (`POC-1001`, `POC-1002`) to MongoDB, so the history agent has something to find.

### What the output looks like

Values below are placeholders. Plate and chassis are masked in the log on purpose.

```
vehicle_licence_front.jpg
   1 forensic : blank=False  ai_score=0.233
   2 gate     : document (vehicle probability 0.007)
   4 doc_type : vehicle_front (0.992)
   5 extract  : 9 fields from the vehicle_front model
vehicle_photo_1.jpeg
   1 forensic : blank=False  ai_score=0.001
   2 gate     : vehicle (vehicle probability 0.977)
   3 damage   : moderate, 3 damaged part(s)
...
6 collect  : 6 documents, 2 damage report(s), 0 flag(s)
7 history  : plate ****345, chassis **************001 -> 2 past claim(s) in MongoDB
8 rag      : 54 facts indexed
9 assistant: assessment written from 22 retrieved facts

--- ASSESSMENT ---
Customer: <owner name>
Vehicle: <plate, chassis, type>
Damage: Moderate damage to front bumper, rear bumper and rear quarter panel
History: Two past claims found
Flags: None
Recommendation: senior assessor review
```

## Test run

One claim of 8 files (6 card sides, 2 damage photos) on a CPU-only laptop. This is a single small test, not an accuracy study.

| Step | Result |
|---|---|
| Gate (Keras) | 77 of 80 held-out images correct after 3 epochs; 8 of 8 claim files routed correctly |
| Document type (PyTorch) | 6 of 6 cards correct, confidence 0.93 to 0.99 |
| Extraction (Azure) | fields returned for all 6 cards, about 4.5 seconds per card |
| Damage (Gemini) | both photos described correctly, 3 to 6 seconds per photo |
| History (MongoDB) | the 2 practice claims were found |
| RAG | 54 facts indexed, 22 retrieved for the assessment |
| Whole flow | 60 to 90 seconds |
| Assistant (Qwen 3B) | recommendation matched the rule in 1 of 4 runs (see limits) |

## Known limits

- **The small LLM is the weak point.** With two past claims the rule asks for a senior assessor. In 4 test runs Qwen 3B recommended that once and "approve" three times, and in one run its History line repeated the damage text instead of the past claims. For real use, apply the rules in code (or use a larger model) and let the LLM only write the text.
- Gemini does not word the damage the same way on every run, so the facts and the assessment change a little between runs.
- Nothing checks that the cards and the photos belong to the same vehicle.
- The MongoDB lookup needs an exact match on plate or chassis number.
- One failing file stops the run. There is no error handling yet.
- Forensic flags are reported but do not stop the flow. Only a blank image is rejected.
- The business rules and the practice claims are made up.

## Privacy

- ID cards and claim photos are personal data. Keep `samples/`, `.env`, notebook outputs and run logs out of the repository. The `.gitignore` in this folder covers the files.
- The flow sends card images to Azure, vehicle photos to Gemini, and the plate and chassis number to MongoDB. Only the last step (Qwen on Ollama) runs fully on the local machine.
- The printed assessment contains customer details. Do not paste real output into issues or screenshots.

## Next steps

1. Move the rule checks into code and keep the LLM for wording.
2. Add a check that the plate in the photos matches the vehicle licence.
3. Handle errors per file, so one bad file does not stop the claim.
4. Run the file graph for several files in parallel.
5. Measure each agent on a labelled test set.
