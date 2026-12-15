# Interview project map

Six project types, one row per ML stage, in short phrases to say in an interview.

Done in your project Suggested addition Not needed

- Bullets are short on purpose: say them in your own words.
- Suggested lines are my recommendations. Say them as "I would add…", not as done.
- Each column's source project is written under its title.
- Row 14, Monitoring, is a plan for every project: one Azure Databricks pipeline, Bronze → Silver → Gold (Medallion), with Unity Catalog for access.
- The Interview notes tab has model answers from your mock interview, how predict_proba decides, linear vs logistic regression, and words to fix.

Project type T 1 2 3 4 5 6 7 8 9 10 11 12 13 14

Columns are the learning type (T), then stages 1 to 14. Tap a project or a square to open it.

## Six project types, stage by stage

Scroll sideways for every column. Tap a column title to open that project on its own.

|  | 1. Classic ML | 2. Deep Learning | 3. Deep + Classic ML | 4. Agentic AI |  | 5. Document AI |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Stage | Project 20: Medical cost prediction | Project 19: Vehicle-or-not classifier, plus the vehicle gate in Project 3 | Project 4: Document type classifier | Project 12: Claims query agents | Project 3: Claim intake flow | Project 8: Trade licence V2, Project 11: Trade licence tables, and the CPU path of Project 1 | Project 1: UAE OCR API, plus your Document Intelligence Studio work |
| Learning type | Supervised regression   Predicts patient out-of-pocket cost   Replaces a half-day manual estimate with an instant one   Classic ML | Supervised binary classification   Vehicle vs not vehicle   Deep learning, transfer learning | Supervised multi-class (6 card sides)   Returns class or UNKNOWN, with confidence   Deep features + classic ML head | Pre-trained LLM, prompt only   Plain English to MongoDB query to answer   GenAI + agentic (5 agents) | Agentic AI in LangGraph   Motor claim, end to end   Trained gate + pre-trained models + LLMs | Pre-trained OCR + rules   Same use as 5b: IDs and police reports (PDFs) to fields and tables   Document AI, CPU only   Internal work: a human reviews every result | Supervised custom models (Studio)   Key-value extraction   Document AI, cloud   For external clients who pay for accuracy |
| 1. Data collection | 3,000 generated rows (practice data)   9 inputs: procedure, age, cost, insurers, premiums   Suggested Real claims data | CIFAR-10 sample: 5,000 photos   Gate: 200 ID cards + 200 car photos   Labels: vehicle = 1 | 6 class folders, one per card side   582 unique training images   Held-out: 61 edge, 30 easy images | Practice data: 8 policies, 40 claims, 5 garages   5 business rules   Suggested Test on real data, read-only | Claim folder: ID card sides + vehicle photos   Past claims in MongoDB | UAE trade licences (17 samples)   Arabic and English | 6 UAE card sides, one folder each   Police reports: Sharjah, Abu Dhabi, Dubai   Samples stored in Blob Storage |
| 2. EDA | Shape, types, describe()   Duplicates and nulls per column   Correlation with target, VIF | Split sizes and vehicle share   Suggested Class balance chart   Suggested Duplicate and blur check | Found 286 of 952 files were duplicates   Found test images leaking into train, then fixed it   Suggested Images per class, resolution, blur, blank images | Suggested Review real user questions   Suggested Group failures by type | Suggested Claim volumes, file mix, rejection reasons | Tables: logged failure cases (missed light-grey tables, merged tables)   Suggested Field-level error review | OpenCV: image count, blur, contrast, channels   Suggested Blur as Laplacian variance; also glare and skew |
| 3. Feature engineering | Age from date of birth when age is missing   Suggested Age bands   Suggested Cost-to-premium ratio   Suggested Interaction features, e.g. age × procedure | No manual features: the CNN learns them   GlobalAveragePooling: 1,280 features | DINOv2 CLS token: 768 numbers, L2-normalised   Cached by MD5 in an NPZ file, used in training only   NPZ saves re-running DINOv2 on every retrain | Prompt: schema + rules + 3 examples (few-shot)   JSON output   TF-IDF picks the relevant rules (RAG) | DINOv2 embeddings for doc type   Perceptual hash for duplicates   Claim facts embedded (fastembed + FAISS) | OCR boxes joined into text lines   Reading order: top to bottom, left to right   Table crops and cell boxes | Fields defined and labelled in Studio |
| 4. Preprocessing | Drop duplicates   Median / mode fill for nulls   IQR capping of outliers   One-hot encoding, StandardScaler | Resize to 96 x 96   Scale pixels to -1..1 (MobileNetV2 input)   Gate: EXIF rotation fix, RGB | EXIF fix, RGB   Resize 256, centre crop 224, normalise   Exact duplicates dropped (MD5) | TF-IDF with English stop words   Suggested Allowed values in the schema (status, city names) | EXIF fix, RGB   Blank check: 99% white pixels   Resize to 96 x 96 for the gate | First 2 pages rendered (100 / 150 DPI)   Grayscale + threshold for table lines   LLC boxes re-read at 300 DPI | Scanned vs text PDF check   Pages rendered at 150 DPI   Arabic text fix   Convert to 3 channels (RGB)   Resize to 600 × 400 |
| 5. Train / test split | 80 / 20 split, random_state 42   5-fold CV on train   Suggested Clean after the split, to avoid leakage | 70 / 15 / 15, stratified   Gate: 80 / 20, stratified | 5-fold StratifiedGroupKFold   Group = source image, so no leakage   Separate edge and easy test sets | None: nothing is trained   Suggested Gold test set: 20 to 30 questions with correct answers | Gate: 80 / 20, stratified | None: nothing is trained   Suggested Labelled test set of licences | Suggested Fixed holdout set: compare each new model with the old one |
| 6. Augmentation | Not applicable | Flip, rotate, zoom   Training data only | Optional degraded copies, training only   Blur, rotation, colour cast, JPEG noise | Not applicable | Suggested Flip and rotate for the gate | Not applicable | Keras: flip, rotate, zoom   Suggested Drop flips: mirrored ID text never appears in real scans |
| 7. Model choice | Linear Regression (baseline)   Ridge (L2) and Lasso (L1)   Lowest test MAE wins | MobileNetV2 (ImageNet), frozen   New Dense(1, sigmoid) head | DINOv2 base (Vision Transformer), frozen   Logistic Regression head   Why: small labelled set, strong frozen features, CPU-friendly, retrains in seconds | Qwen2.5-Coder 3B on Ollama   2 LLM agents: write query, write answer   3 code agents: validate, connect, execute | 9 agents in LangGraph   AI-image detector, MobileNetV2 gate, DINOv2 doc type   Azure extraction, Gemini damage report, Qwen assessment | RapidOCR (PaddleOCR models in ONNX)   Arabic PP-OCRv5 recogniser   Tables: YOLO detector, UNet, SLANet+ | One custom model per card side   Custom models for police reports: fields and tables   Azure Translator for names |
| 8. Library / framework | scikit-learn, statsmodels   pandas, numpy   joblib, FastAPI | TensorFlow / Keras   scikit-learn for split and metrics | PyTorch, Transformers   scikit-learn, joblib   FastAPI | OpenAI client pointed at Ollama   pymongo   scikit-learn (TF-IDF), FastAPI | LangGraph, Pydantic   Keras, PyTorch, scikit-learn   Gemini, Azure, MongoDB, FAISS | rapidocr_onnxruntime, ONNX Runtime   rapid_table (RapidTable)   rapid_table_det (TableDetector)   wired_table_rec (WiredTableRecognition)   PyMuPDF, FastAPI | azure-ai-documentintelligence   Azure Translator   PyMuPDF, rapidfuzz, FastAPI |
| 9. Model training | One pipeline: preprocessing + model   Fitted on train only   Saved with joblib | Adam 1e-3, binary cross-entropy   Up to 10 epochs, early stopping (patience 2)   Gate: 3 epochs, batch 32 | Embed once, then fit Logistic Regression   Refit on all data with the best C   Fit learns weights: 6 rows × 768, plus 6 biases   Saved as one joblib bundle: model, class names, threshold | None: prompt engineering only | Gate: MobileNetV2 head, 3 epochs   Other models pre-trained | None: pre-trained ONNX models | Labelled and trained in Document Intelligence Studio   Hosted by Azure, called by model ID |
| 10. Evaluation | R², MAE, RMSE   Focus: R² about 0.75, MAE about $500   Train vs test R² for overfitting   Residual mean close to 0 | Accuracy, precision, recall, F1   Confusion matrix   Gate: 77 of 80 held-out correct | CV accuracy 99.3%, log-loss 0.054   Edge set 96.7%, 0 silent errors   Per-class report, confusion matrix | Demo: 6 questions, timed   Guardrail test: delete refused   Suggested Execution accuracy on the gold set | Gate: 77 of 80 correct   Doc type: 6 of 6 cards   60 to 90 s per 8-file claim on CPU   Suggested Success rate per agent | About 18 s per PDF on laptop CPU   About 1 GB RAM   Suggested Field accuracy, CER, TEDS for tables | Per-field confidence checked after each retrain   Suggested Studio per-field accuracy and confidence   Suggested Field-level precision and recall |
| 11. Fine-tuning | GridSearchCV on alpha (0.01 to 100)   5-fold, MAE scoring   Suggested To raise R²: log-transform the skewed cost target   Suggested Then try gradient boosting (XGBoost) | Threshold fixed at 0.5   Suggested Unfreeze top layers (true fine-tuning)   Suggested Tune learning rate and threshold | No fine-tuning: DINOv2 stays frozen, only hyperparameters tuned   C searched (0.3 to 10): best 10   Reject threshold searched: best 0.54   Suggested Use the trained threshold in the API (now fixed at 0.8)   Suggested Weak class: add images, re-embed, refit (seconds on CPU) | Temperature 0 (greedy decoding)   2 retries, 100-row limit, 5 s timeout   Suggested Set num_ctx, JSON schema, seed | Gate cut-off 0.5   AI-image flag at 0.90   Temperature 0, retrieval k = 6 | OCR confidence at least 0.85   Table detector score 0.5   Layout zones: left half, top 20% | Fuzzy match at least 0.6   Insurer match score at least 85   Weak field: find the cause (layout, text, or merged layouts)   Add similar images, re-label in Studio, retrain   Suggested Version each model (v1, v2, v3); roll back by switching the model ID |
| 12. Deployment | FastAPI POST /predict   Model cached after first load   Suggested Docker | CLI: train and predict   Gate runs inside the claim intake flow   Suggested FastAPI + Docker | FastAPI POST /classify, GET /health   Loads DINOv2 and the joblib model at startup; NPZ not used   New image: DINOv2 → 768 numbers → predict_proba → 6 probabilities   Suggested Auth, upload size limit, Docker | CLI + optional FastAPI /ask   Read-only MongoDB user   Suggested Docker | CLI script   Suggested FastAPI + Docker | FastAPI /analyze, Basic Auth   Pages OCR'd in parallel   Tables: POC script   Suggested Docker | FastAPI: 9 POST endpoints + /health   Basic Auth   Routed by use case: external clients here, internal work to RapidOCR on CPU   Suggested Docker, CI |
| 13. Post-processing | Prediction floored at 0   Rounded to 2 decimals | Probability above 0.5: vehicle   Gate routes: vehicle to damage agent, document to doc-type agent | Confidence at or above threshold: class   Below threshold: UNKNOWN   One result per PDF page | Allow-list: collections, fields, operators   Unsafe request: refused, never retried   0 rows: skip the LLM   LLM fails: return a plain table | Routing: blank to reject, vehicle to damage, document to doc type   Flags: AI-looking, duplicate, missing documents   History match by vehicle or chassis number | Keyword rules for 7 fields   Phones to E.164   Activities and address rules   Tables to HTML + JSON   ID cards, step 1: drop Arabic (Unicode-range regex)   Step 2: value to the right of its label (coordinates)   Step 3: regex for ID numbers and dates   Step 4: spaCy NER for name and nationality   Step 5: regex validator checks formats | Dates to DD/MM/YYYY   Fields mapped to fixed response keys   Insurer names fuzzy-matched to codes   Error 422 if 3 or fewer fields |
| 14. Monitoring | Suggested Log: inputs and predicted cost per request   Suggested Azure Databricks: Bronze → Silver → Gold   Suggested Gold: input drift vs training data, prediction range   Suggested When actual costs arrive: MAE per month   Suggested Alert: drift or MAE rise → retrain | Suggested Log: label, probability, image size per request   Suggested Azure Databricks: Bronze → Silver → Gold   Suggested Gold: vehicle share per day, low-confidence count   Suggested Alert: class mix shifts → review and retrain | Suggested Log: predicted class, confidence, UNKNOWN flag   Suggested Azure Databricks: Bronze → Silver → Gold   Suggested Gold: UNKNOWN rate and confidence per card side   Suggested Embedding drift vs the training set   Suggested UNKNOWN images → labelling queue → refit | Suggested Log: question, query, verdict, retries, time   Suggested Azure Databricks: Bronze → Silver → Gold   Suggested Gold: refusal rate, retry rate, empty results, latency   Suggested Failed questions → new few-shot examples | Suggested Log: each agent's status, time and errors per claim   Suggested Azure Databricks: Bronze → Silver → Gold   Suggested Gold: failing agent, time per step, claims completed   Suggested Alert: agent failure spike | Suggested Log: per-field confidence, empty fields, time per page   Suggested Azure Databricks: Bronze → Silver → Gold   Suggested Gold: empty-field rate per field, slow pages   Suggested Reviewer corrections → field accuracy over time   Suggested Alert: confidence drop or slow pages | Suggested Log: copy of each JSON response to Blob   Suggested Azure Databricks: Auto Loader → Bronze, Silver, Gold   Suggested Gold: low-confidence fields dashboard, weekly job, email report   Suggested Track Azure cost per page   Suggested Weak fields → label more in Studio, retrain   Suggested Unity Catalog for access control |

## 1. Medical Claim Cost Predictor

1\. Classic ML · Project 20: Medical cost prediction. 13 of 15 stages done, 13 suggestions.

### Claims assistant: plain English → MongoDB answer

How a plain-English question becomes a checked MongoDB query and a short answer, in 9 steps. A local Qwen model writes the query, but it never reaches the database by itself: two guardrails check the question and the query, and a read-only user, a 100-row limit and a 5-second timeout cap what can run.

LLM call Guardrail Plain Python Planned, not built yet

**Orchestration: LangGraph StateGraph**

Steps 2–7 run inside one graph.

- One shared State dict; each agent returns only what it changed
- Conditional edges route retry, refuse and give up
- errors and log lists grow by append (operator.add)
- GenAI + agentic: 5 agents, 2 LLM and 3 code

**Stop: request refused**

No LLM or database call, run ends.

Reached from step 2 (write word found) or step 4 (code-running operator).

1. #### 1 · Input

   Plain code

   User asks in plain English
   - CLI: `claims_graph.py ask "…"`
   - API: FastAPI, POST /ask

   Example: "Which claims are open and above 5000?"
2. #### 2 · Intent gate

   Guardrail

   Runs before any LLM call
   - Regex finds write words: delete, drop, update, insert…
   - Found → stop, refused
   - Not found → step 3

   Tech: Python re, LangGraph START edge

   write word found → Stop: request refused
3. #### 3 · Query generator

   LLM call · Agent 1

   Tech: Qwen2.5-Coder 3B on Ollama (local), via LangChain ChatOpenAI
   - Schema + 3 examples in the prompt
   - Temperature 0 + JSON mode
   - Few-shot prompting, greedy decoding
   - SuggestedSet num_ctx, JSON schema, seed
   - Output: {collection, filter}
   - On a retry, it sees its last error
4. #### 4 · Validator

   Guardrail · Agent 2 · allow-list in Python
   - Only known collections, fields, operators
   - Type and value checks (catches "5000", "Open")
   - Fixable → back to 3, max 3 tries, then give up
   - Code-running operator ($where) → refuse

   fixable: retry (max 3 tries) → step 3

   code-running operator → Stop: request refused
5. #### 5 · Connection

   Plain code · Agent 3
   - Picks the database by name
   - Read-only Mongo user (MONGO_URI_RO)
   - Password stays in env vars; the agent never sees it
6. #### 6 · Executor

   Plain code · Agent 4 · PyMongo
   - find + count_documents
   - Max 100 rows, 5 s timeout (maxTimeMS)
   - Bad query → back to 3
   - Database down → give up at once
7. #### 7 · Answer agent

   LLM call · Agent 5 · RAG + Qwen
   - Retrieves top 2 business rules
   - Hybrid score: 50% TF-IDF + 50% MiniLM embeddings
   - Qwen writes 2–3 sentences from the first 10 rows + rules
   - No invented numbers; plain table if the LLM is down
   - 0 rows: skip the LLM
   - TF-IDF with English stop words
8. #### 8 · Save trace

   Plain code

   One JSON record per question
   - Question, query, verdict, tries, rows, answer, errors, time per step
   - Azure Blob in date folders, or local ./traces
   - Data stays in-house; LangSmith tracing optional (dev only)

   trace files → Next: monitoring
9. #### 9 · Response

   Plain code
   - Answer in 2–3 sentences
   - Plus query, match count, rules used, steps
   - FastAPI JSON, or printed in the terminal
10. #### Next: monitoring

    Planned, not built
    - Databricks Auto Loader reads the trace files
    - Bronze → silver → gold tables
    - Dashboard: retries, refusals, latency
    - Test set of \~30 questions to score accuracy
    - Metric: execution accuracy on the gold set

### Same project on the 15 stages

### Medical cost: patient details → predicted cost

How claim details become an instant cost estimate, replacing a half-day manual one, in 9 steps. One scikit-learn pipeline holds the preprocessing and the model, fitted on train only, so the API repeats exactly what training did.

ML model Guardrail Plain Python Planned, not built yet

**Two phases**

Steps 1–7 run once, offline. Steps 8–9 run on every request.

- Training: data → pipeline saved with joblib
- Prediction: FastAPI loads that one file

**Planned additions**

- SuggestedLog-transform the skewed cost target
- SuggestedThen try gradient boosting (XGBoost)
- SuggestedDocker

1. #### 1 · Data

   Plain Python
   - 3,000 generated rows (practice data)
   - 9 inputs: procedure, age, cost, insurers, premiums
   - SuggestedReal claims data
2. #### 2 · EDA

   Plain Python
   - Shape, types, describe()
   - Duplicates and nulls per column
   - Correlation with target, VIF
3. #### 3 · Split

   Guardrail · against leakage
   - 80 / 20, random_state 42
   - 5-fold CV on train
   - SuggestedClean after the split
4. #### 4 · Clean and prepare

   Plain Python
   - Drop duplicates, median / mode fill
   - IQR capping of outliers
   - Age from date of birth when missing
   - One-hot encoding, StandardScaler
   - SuggestedAge bands, cost-to-premium ratio
   - SuggestedInteraction features, e.g. age × procedure

   Tech: pandas, scikit-learn
5. #### 5 · Train and compare

   ML model · scikit-learn
   - Linear Regression baseline, Ridge (L2), Lasso (L1)
   - GridSearchCV on alpha 0.01 to 100, 5-fold, MAE scoring
   - Lowest test MAE wins
   - Supervised regression: learns by minimising squared error (MSE)

   Tech: scikit-learn, statsmodels, pandas, numpy
6. #### 6 · Evaluate

   Plain Python
   - R² about 0.75, MAE about $500
   - Train vs test R² for overfitting
   - Residual mean close to 0
7. #### 7 · Save

   Plain Python
   - Preprocessing + model as one pipeline
   - Fitted on train only
   - Saved with joblib

   Tech: joblib
8. #### 8 · Serve

   Plain Python
   - FastAPI POST /predict
   - Model cached after first load
   - SuggestedDocker

   Tech: FastAPI
9. #### 9 · Post-process

   Guardrail
   - Prediction floored at 0
   - Rounded to 2 decimals

   logged predictions → Next: monitoring
10. #### Next: monitoring

    Planned, not built
    - Log: inputs and predicted cost per request
    - Azure Databricks: Bronze → Silver → Gold
    - Gold: input drift vs training data, prediction range
    - When actual costs arrive: MAE per month
    - Alert: drift or MAE rise → retrain

### Same project on the 15 stages

1. Learning type
   - Supervised regression
   - Predicts patient out-of-pocket cost
   - Replaces a half-day manual estimate with an instant one
   - Classic ML
2. 1\. Data collection
   - 3,000 generated rows (practice data)
   - 9 inputs: procedure, age, cost, insurers, premiums
   - SuggestedReal claims data
3. 2\. EDA
   - Shape, types, describe()
   - Duplicates and nulls per column
   - Correlation with target, VIF
4. 3\. Feature engineering
   - Age from date of birth when age is missing
   - SuggestedAge bands
   - SuggestedCost-to-premium ratio
   - SuggestedInteraction features, e.g. age × procedure
5. 4\. Preprocessing
   - Drop duplicates
   - Median / mode fill for nulls
   - IQR capping of outliers
   - One-hot encoding, StandardScaler
6. 5\. Train / test split
   - 80 / 20 split, random_state 42
   - 5-fold CV on train
   - SuggestedClean after the split, to avoid leakage
7. 6\. Augmentation
   - Not applicable
8. 7\. Model choice
   - Linear Regression (baseline)
   - Ridge (L2) and Lasso (L1)
   - Lowest test MAE wins
9. 8\. Library / framework
   - scikit-learn, statsmodels
   - pandas, numpy
   - joblib, FastAPI
10. 9\. Model training
    - One pipeline: preprocessing + model
    - Fitted on train only
    - Saved with joblib
11. 10\. Evaluation
    - R², MAE, RMSE
    - Focus: R² about 0.75, MAE about $500
    - Train vs test R² for overfitting
    - Residual mean close to 0
12. 11\. Fine-tuning
    - GridSearchCV on alpha (0.01 to 100)
    - 5-fold, MAE scoring
    - SuggestedTo raise R²: log-transform the skewed cost target
    - SuggestedThen try gradient boosting (XGBoost)
13. 12\. Deployment
    - FastAPI POST /predict
    - Model cached after first load
    - SuggestedDocker
14. 13\. Post-processing
    - Prediction floored at 0
    - Rounded to 2 decimals
15. 14\. Monitoring
    - SuggestedLog: inputs and predicted cost per request
    - SuggestedAzure Databricks: Bronze → Silver → Gold
    - SuggestedGold: input drift vs training data, prediction range
    - SuggestedWhen actual costs arrive: MAE per month
    - SuggestedAlert: drift or MAE rise → retrain

## Questions from your mock interview

Short answers to say out loud. The grey label names the project.

| Question | Answer to give |
| --- | --- |
| UAE OCR API Walk me through the pipeline. | Six card sides, one folder each. EDA with OpenCV: image count, blur, contrast, channels. Convert to RGB, resize to 600 × 400, rotate and zoom for more samples. Upload to Blob Storage, label and train in Document Intelligence Studio. A FastAPI service turns Azure's output into our JSON. |
| UAE OCR API A key field keeps scoring low. What do you do? | Find the cause: layout, text, or merged layouts. Add similar images, re-label in Studio and retrain. I'd also compare old and new models on the same fixed holdout set and version them, so we can roll back by switching the model ID. |
| UAE OCR API Why both RapidOCR and Azure? | We route by use case. External clients who pay for accuracy go to the Azure custom model. Internal work goes to RapidOCR on CPU to cut cloud cost, since a human reviews every result anyway. |
| UAE OCR API How does raw OCR text become fields? | In order: drop Arabic with a Unicode-range regex, take the value to the right of each label using coordinates, regex for ID numbers and dates, spaCy NER for name and nationality, then a regex validator checks formats. |
| Medical cost prediction What problem does it solve? | The insurer took half a day to estimate what a procedure would cost a patient. The model predicts it instantly from historical claims, using age and other factors. R² about 0.75, MAE about $500. |
| Medical cost prediction How would you raise R²? | Better features first: log-transform the skewed cost target and add interaction features. Then try gradient boosting such as XGBoost, tuned with grid search. Ridge and Lasso curb overfitting, so on their own they rarely raise R². |
| Document type classifier Why DINOv2 and logistic regression, not a fine-tuned CNN? | The labelled set was small. Frozen DINOv2 gives strong features out of the box, it runs on CPU, and adding a new document type only means refitting logistic regression, which takes seconds. |
| Document type classifier How is a new image classified? | The API loads the joblib model once. DINOv2 turns the image into 768 numbers. `predict_proba` multiplies them with each class's learned weights, adds the bias, and softmax gives six probabilities. The highest wins; below 0.8 the answer is UNKNOWN. |
| Document type classifier What did you evaluate, and when? | Before deployment: 5-fold cross-validation picks C, measured with accuracy, log loss and a confusion matrix, then the hard edge-case test set. 99.3% in cross-validation, 96.7% on edge cases. Only then deploy. |
| Document type classifier Where is the fine-tuning? | There isn't any: DINOv2 stays frozen. Only hyperparameters are tuned: C by cross-validation, plus the reject threshold. To improve a weak class, add images, re-embed and refit. |
| Both regression projects Linear vs logistic regression? | Linear regression predicts a number; logistic regression predicts class probabilities. Both use a weighted sum plus a bias, and logistic passes it through sigmoid or softmax. |

## How predict_proba decides

Document type classifier. Two files, two jobs.

| File | What's inside | Used when | Why it exists |
| --- | --- | --- | --- |
| NPZ | A 768-number vector for every training image, keyed by its MD5 hash | Training only | So DINOv2 doesn't re-embed the same images on every retrain |
| joblib | The trained model: weights (6 × 768) and 6 biases, plus class names and threshold | Every prediction, loaded by the API | It is the learned model |

1. **Training, once.** `fit` reads the NPZ vectors and their labels and learns a weight table W, 6 rows × 768, plus 6 biases b. Both are saved in the joblib file.
2. **New image.** Same preprocessing, then DINOv2 gives x: 768 numbers.
3. **One score per class.** zk = wk · x + bk: multiply the 768 pairs, add them up, add the bias.
4. **Softmax.** Turns the 6 scores into probabilities that add up to 1.
5. **Answer.** The highest probability wins; below 0.8 the API returns UNKNOWN.
6. **Not used.** No cosine similarity, no nearest match, no NPZ at prediction time.

**Tiny example: 3 numbers, 2 classes**

New image x = 1, 2, 3

Emirates ID weights 0.5, 0.5, 0.5 → 0.5 + 1 + 1.5 = **3.0**

Driving licence weights 0.1, 0.1, 0.1 → 0.1 + 0.2 + 0.3 = **0.6**

Softmax(3.0, 0.6) ≈ 92% Emirates ID, 8% driving licence → Emirates ID wins.

In code: `model = joblib.load(...)`, then `model.predict_proba([x])`

## Linear vs logistic regression

| Aspect | Linear regression | Logistic regression |
| --- | --- | --- |
| Question it answers | How much? | Which one? |
| Output | Any number, even negative | A probability from 0 to 1 for each class |
| How it works | Weighted sum + bias is the answer | Weighted sum + bias, then sigmoid (2 classes) or softmax (more) |
| Learns by minimising | Squared error (MSE) | Log loss (cross-entropy) |
| Evaluated with | MAE, RMSE, R² | Accuracy, precision, recall, F1, confusion matrix |
| Your project | Medical cost prediction | Document type classifier |

One line: linear regression predicts a continuous value; logistic regression predicts class probabilities from the same weighted sum, passed through sigmoid or softmax.

## Say it right

Slips from the mock interview, and what to say instead.

| Avoid | Say instead | Why |
| --- | --- | --- |
| A CNN can only predict two labels | A softmax head handles any number of classes | CNNs and logistic regression handle six classes easily |
| Fine-tuning, for scikit-learn models | Hyperparameter tuning | Fine-tuning means updating a pretrained network's weights |
| predict_proba compares with the weights, or finds the nearest | It multiplies the vector with the learned weights | It scores each class; nothing is compared |
| Cosine similarity against the NPZ | The NPZ is a training cache; the joblib model predicts | The most likely follow-up trap |
| DINOv2 is good at retraining | DINOv2 gives strong features out of the box, used frozen | It is never retrained |
| The softmax output is the evaluation | That's prediction. Evaluation is CV accuracy, log loss, confusion matrix | Evaluation comes before deployment |
| Shape, nulls, dtypes, for images | Images per class, resolution, blur, blank and duplicate images | Those words are for tabular data |
| Flatten and normalise, before Azure | Leave it out | Azure trains on the images itself |
| Flip, for ID cards | Rotate and zoom | Mirrored text never appears in real scans |
| CI/CD pipeline, for the monitoring part | Monitoring pipeline, or MLOps | CI/CD is about building and shipping code |
| We use Databricks | I proposed a Databricks monitoring layer | You haven't used it hands-on, so expect follow-ups |
| Auto coder, unique catalog | Auto Loader, Unity Catalog | Exact product names |
| Spazi, quads match | spaCy, fuzzy matching | Exact names |
| We don't want any cost efficiency | We wanted cost efficiency for internal work | You meant the opposite |
| R² 0.25 | R² about 0.75 | 0.25 means the model explains only a quarter of the variance |
| Only 50 to 70 documents | 582 unique training images, about 100 per class | The numbers in your code; check which you mean |

## Introduce yourself

Recall it as one straight line of seven steps. Say the middle column; the right column is your proof if they ask. Skills and projects climb the same ladder, from classic ML to fine-tuned VLMs.

Who I am → Skills → Projects → Current role → Strengths → Fit → Close

| Step | Say this | Back it up with |
| --- | --- | --- |
| 1. Who I am | Peter Leo, GenAI / AI Engineer, about 6 years in AI and ML, now in insurance | Focus: Document AI, computer vision, classic ML   LLM fine-tuning and agentic GenAI |
| Career path | Sutherland (2021) → Amazon Development Center (2022–25) → Anoud Technologies (Dec 2025–now) | Amazon: GenAI and RAG, multimodal assistants, chatbots with citation-backed answers   Anoud: Document AI for claims, KYC, underwriting and fraud checks   12 AI systems: 5 in production, 7 POCs |
| 2. Technical skills | Classic ML → Deep learning → Document AI → GenAI and agents → Fine-tune and serve | Classic ML: scikit-learn, pandas, NumPy, GridSearchCV   Deep learning: PyTorch, TensorFlow / Keras, MobileNetV2, DINOv2, YOLOv8, OpenCV   Document AI: Azure Document Intelligence, RapidOCR (ONNX), PyMuPDF, spaCy, RapidFuzz   GenAI: LangChain, LangGraph, RAG (TF-IDF + MiniLM, FAISS), Qwen, Gemini   Fine-tune and serve: QLoRA (Unsloth, PEFT), 4-bit GGUF, vLLM, llama.cpp, Ollama   Engineering: Python, FastAPI, Docker, MongoDB, Azure Blob |
| 3. Key projects | Claim cost → Vehicle photo → ID card type → Claims query → Claim intake → OCR → VLM distillation | Claim cost: linear regression, R² about 0.75, MAE about $500   Vehicle photo: frozen MobileNetV2, 77 of 80 correct   ID card type: DINOv2 + logistic regression, 99.3% CV   Claims query: 5 LangGraph agents, local Qwen, read-only guardrails   Claim intake: 9 agents, 60–90 s per claim on CPU   OCR: Azure custom models + RapidOCR on CPU   VLM: 122B teacher → Gemma 4 E2B, QLoRA, 4-bit GGUF |
| 4. Current role at Anoud | I lead a team of 5, design Document AI pipelines, run the UAE OCR API, and route each job to Azure or CPU by use case | Team: lead a team of 5 members   OCR API: 9 FastAPI endpoints, Azure Document Intelligence custom models   Routing: Azure for clients, RapidOCR (ONNX) on CPU for internal work, 70–80% less cloud OCR cost   Post-processing: regex, coordinates, spaCy NER, RapidFuzz, Arabic-English text   Private GenAI: local Qwen / VLMs, QLoRA, 4-bit GGUF on llama.cpp, data kept in-house   Review tools: Streamlit human-in-the-loop, reviewed records → fine-tuning data   Guardrails: intent gate, allow-list, read-only DB user, row and time limits |
| 5. Strengths | End-to-end ownership · Data quality first · Right tool for the data · Cost-aware design · Safe, private GenAI · Production debugging · Eager to learn new things | **End to end:** data, EDA, model, FastAPI and the checks around them   **Data quality:** found 286 duplicates in 952 files and test images leaking into training, then fixed it   **Right tool:** frozen DINOv2 + logistic regression for a small labelled set, instead of fine-tuning by default   **Cost:** CPU where a person reviews the result, cloud where accuracy pays   **Safety:** the LLM never reaches the database unchecked; customer data stays in-house   **Debugging:** traced VLM memorization, ONNX Runtime contention and concurrency deadlocks   **Eager to learn:** moved from classic ML to deep learning, Document AI, agentic GenAI with LangGraph, and QLoRA fine-tuning and distillation of VLMs |
| 6. Fit for this role | Their need → the project that proves I can do it | Pick one or two requirements from the job post before the interview   Document AI → OCR API · agents → claims query assistant · private LLMs → VLM distillation |
| 7. Closing | "That's me in short: I take AI from raw documents to a working, monitored API, with real care for data quality, cost and safety, and I'm confident I can do the same for your team." | "Thank you for your time. I'd be happy to walk you through any of these projects."   Say it slowly, with a smile, then stop and let them ask |

**60-second version**

"Hi, I'm Peter Leo, a GenAI / AI Engineer with about 6 years in AI and ML, now in the insurance domain at Anoud Technologies. Before that I spent over three years at Amazon Development Center building GenAI and RAG solutions.

Today I lead a team of five and design Document AI pipelines: OCR, computer vision and local language models that turn ID cards, police reports and claim photos into checked data. On our UAE OCR API, sending internal work to CPU OCR instead of the cloud cut OCR cost by 70 to 80 percent.

I've also built agentic systems in LangGraph, like a claims assistant that turns plain English into safe MongoDB queries, and I've fine-tuned and distilled vision-language models for private deployment.

I care about data quality, cost and safety, and I'm confident I can bring the same to your team. Thank you for your time, and I'd be happy to walk you through any of these projects."

## Every project at a glance

All seven projects from the map, one row each. Read across a row to retell a project from data to monitoring. The grey label is the project type.

Type → Data → EDA → Features → Preprocess → Split → Augment → Model → Library → Train → Evaluate → Tune → Deploy → Post-process → Monitor

| Project | Type | Data | Prep and split | Model | Tune | Result | Serve and rules | Watch (plan) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 · Classic ML Medical claim cost | Supervised regression | 3,000 practice rows, 9 inputs | Dedupe, median / mode fill, IQR cap, one-hot, scale · 80 / 20 | Linear → Ridge, Lasso | GridSearchCV on alpha, 5-fold, MAE | R² about 0.75, MAE about $500 | FastAPI /predict · floor at 0, 2 decimals | Input drift, MAE per month |
| 2 · Deep learning Vehicle photo | Binary, transfer learning | CIFAR-10 sample, 5,000 · gate: 200 cards + 200 cars | 96 × 96, scale −1..1, flip / rotate / zoom · 70 / 15 / 15 | MobileNetV2 frozen + sigmoid head | Adam 1e-3, early stopping · cut-off 0.5 | Gate: 77 of 80 | CLI · vehicle → damage agent, document → doc type | Vehicle share, low-confidence count |
| 3 · Deep + classic ML ID card type | Multi-class, 6 card sides | 582 unique images · 286 of 952 were duplicates | EXIF fix, crop 224, MD5 dedupe · StratifiedGroupKFold | DINOv2 frozen → 768 numbers → logistic regression | C = 10, threshold 0.54 · no fine-tuning | CV 99.3%, edge set 96.7% | FastAPI /classify · below threshold → UNKNOWN | UNKNOWN rate, embedding drift |
| 4 · Agentic AI Claims query assistant | Pre-trained LLM, 5 agents | 8 policies, 40 claims, 5 rules (practice) | Schema + rules + 3 examples · TF-IDF picks the rules | Qwen2.5-Coder 3B on Ollama | Temperature 0, 3 tries, 100 rows, 5 s | 6 demo questions · delete refused | CLI or FastAPI /ask · read-only user, allow-list | Refusal and retry rate, latency |
| 4 · Agentic AI Motor claim intake | LangGraph, 9 agents | Claim folder: ID cards + vehicle photos | EXIF fix, blank = 99% white, perceptual hash | Gate + DINOv2 + Azure + Gemini + Qwen | Gate 0.5, AI-image flag 0.90, k = 6 | 60–90 s per claim on CPU | CLI · flags: AI-looking, duplicate, missing | Failing agent, time per step |
| 5 · Document AI OCR on CPU | Pre-trained OCR + rules | 17 trade licences, Arabic + English | Render 100 / 150 DPI, re-read at 300 DPI | RapidOCR (ONNX) · YOLO + SLANet+ for tables | OCR confidence ≥ 0.85, table score 0.5 | About 18 s per PDF, about 1 GB RAM | FastAPI /analyze · drop Arabic → coordinates → regex → spaCy → validator | Empty-field rate, slow pages |
| 5 · Document AI OCR on Azure | Supervised custom models | 6 card sides + police reports, in Blob | RGB, 600 × 400, rotate + zoom (no flip) | One Azure custom model per card side | Weak field → add images, re-label, retrain | Per-field confidence after each retrain | 9 FastAPI endpoints · fuzzy match, DD/MM/YYYY, 422 if 3 or fewer fields | Low-confidence fields, cost per page |

Watch is one plan for every project: log → Databricks Bronze → Silver → Gold → alert → retrain. Say "I proposed", not "we use".

## Each project as one flow

The step-by-step flow from the One project tab, as a single line.

| Project | Flow |
| --- | --- |
| Medical claim cost | Data → EDA → Split → Clean → Train and compare → Evaluate → Save → Serve → Post-process |
| Vehicle photo | Data → Preprocess → Split → Augment → Model → Train → Evaluate → Decide → Use |
| ID card type | Data → Clean → Preprocess → Embed → Fit → Evaluate → Save → Serve → Decide |
| Claims query assistant | Input → Intent gate → Query generator → Validator → Connection → Executor → Answer → Save trace → Response |
| Motor claim intake | Input → Blank check → AI-image check → Duplicate check → Vehicle gate → Damage report → Doc type and extraction → History match → Assessment |
| OCR on CPU | Input → Render → OCR → Confidence gate → Lines and layout → Fields → Tables → Response |
| OCR on Azure | Build: Collect → EDA → Prepare → Upload to Blob → Annotate → Train → Check Each request: Input → PDF check → Extract → Translate → Match → Format → Completeness check → Response |

## Interview answers in one line

The Interview notes tab, cut to one line each.

| If they ask | Say |
| --- | --- |
| A key OCR field scores low? | Find the cause → add images → re-label → retrain → compare on a holdout → roll back by model ID |
| Why both Azure and RapidOCR? | Clients pay for accuracy → Azure · internal work, a person reviews → CPU |
| Raw OCR text to fields? | Drop Arabic → coordinates → regex → spaCy NER → validator |
| How would you raise R²? | Log-transform the target → interaction features → XGBoost · Ridge and Lasso only curb overfitting |
| Why DINOv2 + logistic regression? | Few labels → strong frozen features → runs on CPU → refit in seconds |
| How does predict_proba decide? | Weights · x + bias per class → softmax → highest wins · below 0.8 → UNKNOWN |
| NPZ or joblib? | NPZ = training cache of embeddings · joblib = the model, used for every prediction |
| Where is the fine-tuning? | None: DINOv2 stays frozen · only C and the threshold are tuned |
| Evaluation or prediction? | Evaluation comes before deployment: CV accuracy, log loss, confusion matrix · the softmax output is prediction |
| Linear vs logistic? | How much vs which one · MSE vs log loss · R², MAE vs accuracy, F1 |
| How do you monitor? | I proposed Databricks: logs → Bronze → Silver → Gold → alert → retrain |
| Say it right | Hyperparameter tuning · Auto Loader · Unity Catalog · spaCy · rotate and zoom, not flip · R² 0.75 · 582 images |

Full intro, part by part

1. 1\. Name and title
   - "Hi, I'm Peter Leo, a GenAI / AI Engineer and Data Scientist specialising in Document AI."
   - About 6 years in AI and ML, currently building AI systems for the insurance domain
   - Focus: Document AI, computer vision, classic ML, LLM fine-tuning and agentic GenAI
   - One line to open with: "I build AI systems that turn insurance documents and photos into checked, structured data, and I take them from raw data to a working API."
2. 2\. Career path
   - **Anoud Technologies**, Dec 2025 – present: Document AI and GenAI for insurance, covering claims, KYC, underwriting and fraud checks across GCC markets
   - **Amazon Development Center**, Apr 2022 – Dec 2025: GenAI and RAG solutions, multimodal assistants and chatbots with citation-backed answers, and end-to-end GenAI pipelines with CI/CD and monitoring
   - **Sutherland Global Services**, Jan 2021 – Dec 2021: where I started my career
   - So far: 12 AI systems delivered, 5 in production and 7 proofs of concept
   - Way of working: end to end, from data collection and EDA to training, evaluation, FastAPI deployment and monitoring
3. 3\. Technical skills
   - **Languages and serving:** Python, FastAPI, Pydantic, AsyncIO, Docker, MongoDB / PyMongo, SQL, Azure Blob Storage
   - **Classic ML:** scikit-learn (Linear, Ridge, Lasso and Logistic Regression), GridSearchCV, cross-validation, pandas, NumPy, statsmodels
   - **Deep learning and vision:** PyTorch, TensorFlow / Keras, MobileNetV2 transfer learning, DINOv2 (Vision Transformer), YOLOv8, OpenCV
   - **Document AI:** Azure Document Intelligence custom models, RapidOCR (PaddleOCR on ONNX), YOLO table detection and SLANet+, PyMuPDF, spaCy NER, RapidFuzz, Arabic-English text handling
   - **GenAI and agents:** LLMs and VLMs, RAG (TF-IDF + MiniLM, FAISS), LangChain, LangGraph, Qwen and Gemini, few-shot prompting, guardrails
   - **Fine-tuning and private serving:** QLoRA with Unsloth and PEFT, 4-bit GGUF quantization, vLLM, llama.cpp, Ollama
   - **Metrics:** R², MAE, RMSE for regression; accuracy, precision, recall, F1, log loss and confusion matrix for classification
4. 4\. Project experience
   - **Medical claim cost predictor:** scikit-learn regression that replaces a half-day manual estimate; R² about 0.75, MAE about $500
   - **Vehicle photo classifier:** frozen MobileNetV2 with a sigmoid head; 77 of 80 correct as the claim intake gate
   - **ID card type classifier:** frozen DINOv2 + logistic regression over 6 card sides; 99.3% in cross-validation, 96.7% on hard edge cases
   - **Claims database query assistant:** plain English → checked MongoDB query → short answer, with 5 LangGraph agents on a local Qwen2.5-Coder and read-only guardrails
   - **Motor claim intake pipeline:** 9 LangGraph agents for blank, AI-image and duplicate checks, damage report and assessment; 60–90 s per claim on CPU
   - **ID and police report OCR:** Azure custom models for external clients, RapidOCR on CPU for internal work
   - **VLM distillation:** a 122B-parameter teacher distilled into a compact Gemma 4 E2B model, fine-tuned with QLoRA and served as 4-bit GGUF on llama.cpp
5. 5\. Current responsibilities
   - Lead a team of 5 members
   - Design Document AI pipelines that combine OCR, computer vision, local SLMs / VLMs and rule-based post-processing
   - Run and improve the UAE OCR API (9 FastAPI endpoints for ID cards and police reports): weak field → find the cause, add images, re-label, retrain
   - Route by use case: Azure custom models for external clients, CPU RapidOCR for internal work, cutting cloud OCR cost by 70–80%
   - Keep customer data in-house: private on-premise models with 4-bit quantization, logs and traces kept in our own Azure storage
   - Handle Arabic-English documents: right-to-left text, glyph shaping, reading order and name matching
   - Build Streamlit human-in-the-loop review tools that turn reviewed records into clean fine-tuning datasets
   - Guard GenAI features: intent gate, allow-list validator, read-only database user, row and time limits
   - Proposed a monitoring layer for all projects: logs → Bronze, Silver, Gold tables → low-confidence fields, drift and retrain triggers
6. 6\. Professional strengths
   - **End-to-end ownership:** data, model, API and the checks around them
   - **Data quality first:** found 286 duplicates in 952 files and test images leaking into training, then fixed it
   - **Right tool for the data:** frozen features and a simple head when labels are few, instead of fine-tuning by default
   - **Cost-aware design:** CPU where a person reviews the result, cloud where accuracy pays
   - **Safe, private GenAI:** the LLM never reaches the database unchecked, and customer data stays in-house
   - **Debugging in production:** traced VLM memorization, ONNX Runtime contention and concurrency deadlocks to their causes
   - **Eager to learn new things:** grew from classic ML to deep learning, Document AI, agentic GenAI in LangGraph, and QLoRA fine-tuning and VLM distillation
7. 7\. What I bring to this role
   - Hands-on depth across classic ML, deep learning, Document AI and agentic GenAI
   - Experience shipping on CPU and on-premise, not only in the cloud
   - Insurance domain knowledge: claims, KYC, underwriting and government documents
   - Tailor this part for each job: name one or two of its requirements and the project that proves each
8. 8\. Closing statement
   - "That's me in short: I take AI from raw documents to a working, monitored API, with real care for data quality, cost and safety."
   - "I'm confident I can bring the same to your team. Thank you for your time, and I'd be happy to walk you through any of these projects."

## Search results