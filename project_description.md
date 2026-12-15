# Project technical stages

Built on 2026-12-11 by reading the code of each project. The 20 projects are in rank order, strongest first, the same order as the ranked list.

How to read it:

- Each stage header ends with where the code is: function or class, file, line range. Line numbers are as of 2026-12-11 and move when a file is edited.
- Each bullet is one fact from the code. A bracket such as "(from README)" marks a number that comes from a document in the folder, not from code.
- Every bullet was checked against the code a second time in a separate pass. Nothing was run: the notes describe what the code says, not measured behaviour.

## Contents

1. [UAE OCR API](#1-uae-ocr-api)
2. [VL OCR API](#2-vl-ocr-api)
3. [Claim intake flow](#3-claim-intake-flow)
4. [Document type classifier](#4-document-type-classifier)
5. [Claim forensics API](#5-claim-forensics-api)
6. [Clause recommender](#6-clause-recommender)
7. [Vehicle damage detection API](#7-vehicle-damage-detection-api)
8. [Trade licence V2](#8-trade-licence-v2)
9. [Local small-model OCR](#9-local-small-model-ocr)
10. [KYC validation](#10-kyc-validation)
11. [Trade licence tables](#11-trade-licence-tables)
12. [Claims query agents](#12-claims-query-agents)
13. [Claim attachment intake](#13-claim-attachment-intake)
14. [Trade licence VL-only extractor](#14-trade-licence-vl-only-extractor)
15. [Query OCR API](#15-query-ocr-api)
16. [Voice form](#16-voice-form)
17. [Police report APIs](#17-police-report-apis)
18. [Fleet Excel codes](#18-fleet-excel-codes)
19. [Vehicle-or-not classifier and medical image practice](#19-vehicle-or-not-classifier-and-medical-image-practice)
20. [Medical cost prediction](#20-medical-cost-prediction)

## Where the code differs from the short description

Read these before an interview. Each one is a place where the code does less, or something different, than a one-line summary of the project suggests.

- **1. UAE OCR API:** the card-type check (anchor keywords, 40% rule) exists, but its call in main.py is commented out.
- **2. VL OCR API:** the Azure engine entry is commented out, and the image-shrinking step exists but is not called.
- **5. Claim forensics API:** Forensics/main_21_11.py no longer exists. The notes describe Forensics/Forensic_API_11_12/main.py, the current version.
- **6. Clause recommender:** in app.py, Gemini suggests extra clauses from the business description and never sees the historical candidates. LLM ranking of candidates exists only in Workbook.ipynb.
- **7. Vehicle damage detection API:** the 0.95 confidence argument for car views is never used, and the repair cost comes from Qwen3-VL (the Gemini cost script is not imported).
- **8. Trade licence V2:** the hub main.py mounts the V3 router as the file is now; the V2 router is not imported there.
- **9. Local small-model OCR:** the Qwen2-VL endpoint returns the raw model text; its JSON parsing step is commented out.
- **10. KYC validation:** the final version matches keywords by plain substring (the fuzzy matcher is defined but not called), and the face check runs on DeepFace defaults with no threshold set in the code.
- **11. Trade licence tables:** the README results table is an unfilled placeholder, so there are no result numbers to quote.
- **17. Police report APIs:** a request sent with no credentials is let through.

## 1. UAE OCR API

Code: OCR/UAE_OCR_27_08/UAE_OCR_16-11-2026 (main.py, utils.py, police_report_parser/parser.py, police_report_parser/sharjah.py, police_report_parser/abudhabi.py, police_report_parser/dubai.py)

### Type (app, main.py lines 57-60)
- A FastAPI service that reads UAE motor insurance documents and returns structured JSON (purpose from README)
- Cards: one Azure Document Intelligence custom model per card side (from README), model name set in .env. No training code in this folder
- Police reports: PyMuPDF text and table rules for PDFs with a text layer, Azure custom models for scans and all Sharjah reports
- Azure Translator gives English and Arabic versions of names and similar text
- Tesseract is used only to pick a layout or find report pages, not to read fields
- Input: one uploaded file per request. Output: JSON with message, messageType and response

### Endpoints and routing (router, main.py lines 55-103)
- Nine POST endpoints on one APIRouter, each taking one multipart upload field named file
- Six card endpoints under /uae: license_front, license_back, residence_front, residence_back, vehicle_front, vehicle_back
- Three police report endpoints: /police_report/rafid (Sharjah), /police_report/saaed (Abu Dhabi), /police_report/dubai
- Card endpoints call extract_document with that card's model name (set in .env) and a formatter function
- parse_police_report maps the source name to sharjah.parse, abudhabi.parse or dubai.parse (police_report_parser/parser.py lines 159-169)
- GET /health sits outside the router and returns status, service name and version

### Card OCR call and date clean-up (analyze_document, utils.py lines 100-103; parse_handler, utils.py lines 105-110; DATE_PATTERNS and convert_date_pattern, utils.py lines 112-130)
- analyze_document calls begin_analyze_document with the model name and the upload bytes, then waits for the result
- Only the first document in the result is used (documents[0].fields)
- parse_handler lower-cases each field name and keeps the field's content text
- convert_date_pattern has six regex patterns: numeric dates, month-name dates and ISO timestamps
- A non-empty value is changed only when the whole value matches a date pattern (re.fullmatch)
- dateutil parses it, day first unless it starts with four digits followed by -, / or a dot. Output is DD/MM/YYYY

### Card formatters (parse_driver_front_info to parse_vehicle_back_info, utils.py lines 132-246)
- Six functions, one per card side, map Azure field names to fixed response keys
- Name, nationality, place of issue, occupation, employer, owner, origin and vehicle type also get an Arabic copy (to_arabic)
- License back: find_match picks the closest of 2 transmission values or 9 vehicle classes
- find_match uses difflib SequenceMatcher and accepts a match only when the ratio is above 0.6
- Arabic for permitted vehicles comes from the fixed VEHICLE_TRANSLATIONS dictionary, not from the translator
- Residence back keeps issuing place only if under 15 characters. Vehicle back keeps the first run of digits of gross weight

### Translation (translate and fix_arabic, utils.py lines 67-80)
- translate sends one text to the Azure Translator client with a source and a target language
- to_arabic is English to Arabic and to_eng is Arabic to English (functools.partial)
- Empty text returns None with no service call
- fix_arabic runs only on Arabic input that contains presentation-form characters (Unicode FE70 to FEFF)
- It reverses the string and applies NFKC normalisation (turns display glyphs back into base letters)
- It then puts digits and Latin text back in order, removes tatweel (the stretch character) and collapses repeated spaces

### Sharjah reports (parse and _identify_report_format, police_report_parser/sharjah.py lines 28-133)
- Rafid reports always go to an Azure custom model: one for the new layout, one for the old (names fixed in code)
- Layout check: page 1 rendered at 150 DPI, top third cropped, Tesseract run with --psm 6 (treat as one text block)
- Each layout has 3 keywords. The layout with more hits wins, and a tie picks the new layout
- Fields are split by key prefix into liable, affected and general info (group_fields_by_party_prefix)
- _build_party_profile (lines 141-249) builds driver_detail, insurance_detail and vehicle_detail for each party
- Driver name is translated to Arabic. Insurer name, gender and date of birth go through to_eng

### Abu Dhabi reports (parse, police_report_parser/abudhabi.py lines 15-25; _parse_editable, police_report_parser/abudhabi.py lines 33-115; _parse_scanned, police_report_parser/abudhabi.py lines 436-485)
- The PDF is opened in memory with PyMuPDF. is_scanned_pdf is True when no page has text (police_report_parser/parser.py lines 102-111)
- Text-layer PDF: tables are read with PyMuPDF find_tables, with no Document Intelligence call
- Sections are found by the keywords FAULTY PARTY, NON FAULTY PARTY and PROPERTY DAMAGES (_extract_party_table, lines 187-209)
- Rows hold value and label pairs. The English part of each label becomes a snake_case key (_parse_party_table_rows, lines 212-242)
- Incident number: first run of 13 or more digits in the five text spans starting at the "Accident Report" heading
- Scanned PDF: sent to an Azure custom model. Combined fields are split by comma or newline (_build_scanned_party_profile, lines 488-551)

### Dubai reports, text-layer path (_parse_editable_pdf, police_report_parser/dubai.py lines 42-99)
- Used when is_scanned_pdf is False. Text spans come from get_text("json", sort=True) and tables from find_tables
- Report number: first run of 8 or more digits before the Arabic accident-data heading. Security code: a 5 to 6 digit run
- _extract_party_tables (lines 222-308) finds the header row naming both "Affected Party" and "Liable Party", then reads label and value cells
- Each party keeps two copies: shaped text (display-order Arabic) for the response, raw text for translation and insurer lookup
- _safe_get_with_fallback and _get_pair also try key names with leading letters cut off (for example iver_name for driver_name)
- The make-model-color-year cell is split on dashes. The two party lists are built in ThreadPoolExecutor(max_workers=6)

### Dubai reports, scanned path (_parse_scanned_pdf, police_report_parser/dubai.py lines 578-648)
- require_tesseract raises OCRError 422 if no Tesseract binary is found
- Each page is scored against 7 keywords (for example "DUBAI POLICE", "Report Number"). Pages with more than 2 hits are kept
- Text for scoring: the page text layer, or if that is empty, Tesseract (--psm 6) on the top 300 pixel rows of a 150 DPI render
- Each kept page is rendered to PNG at 150 DPI and sent to the Dubai Azure custom model
- _extract_rtl_field_text (lines 651-666) rebuilds the makeModelColorYear field by sorting its words right to left by x position
- Fields prefixed liable_ form a FAULTY party and affected_ a NON FAULTY party, one pair per page

### Insurer code lookup (lookup_insurer_code and lookup_insurer_code_dual, police_report_parser/parser.py lines 196-289)
- insurers.json is loaded once at import: each insurer has a code, Arabic name and aliases, English name and aliases
- Names are normalised first: English lower-cased without punctuation, Arabic without diacritics and with letter variants unified
- Score per candidate is the highest of rapidfuzz token_sort_ratio, token_set_ratio and partial_ratio
- A match needs a score of 85 or more. Otherwise the code is "0"
- lookup_insurer_code_dual tries the Arabic name first, then the English name (used by Sharjah and scanned Dubai)
- lookup_insurer_code scores one text against both languages and keeps the better one (used by Abu Dhabi and text-layer Dubai)

### Response and errors (extract_document and ocr_error_handler, main.py lines 37-65)
- Success body: message "success", messageType "S" and response holding the fields
- Card endpoints catch every exception, log it and return a fixed body with messageType "E"
- OCRError (police_report_parser/parser.py lines 12-17) carries a status code. Its handler returns that code with messageType "E"
- Codes raised: 400 (upload does not open as a PDF), 404 (unknown source), 422 (Tesseract missing or too few fields). Default is 500
- Text-layer Abu Dhabi and Dubai end with ensure_report_parsed: 422 when 3 or fewer response fields have a value (police_report_parser/parser.py lines 172-176)
- A card-type check (anchor keywords, 40% hit rule, utils.py lines 82-98) exists, but its call in main.py is commented out

### Security, config and logging (require_basic_auth, main.py lines 18-35)
- Every POST endpoint requires HTTP Basic Auth through a router dependency. Username and password are set in .env
- The app raises RuntimeError at start-up if either value is missing or blank
- Credentials are compared with secrets.compare_digest (constant-time comparison)
- Wrong credentials get 401 with a WWW-Authenticate header
- Azure endpoints, keys and the six card model names are set in .env. Tesseract and insurer file paths can be overridden there
- setup_logging (utils.py lines 51-61) logs to console and a rotating file: 10 MB per file, 5 backups


## 2. VL OCR API

Code: OCR/VL_version_OCR (app.py, routers/extract.py, services/llm_engine.py, services/yolo_splitter.py, config/output_keys.py, config/document_anchors.py)

### Type (make_route, routers/extract.py lines 29-39; app, app.py lines 12-22)
- FastAPI service that reads fields from driving licences, residency permits, vehicle registrations and passports
- Two models in a row: a YOLO detector crops each document, then a vision language model (VLM, a model that reads an image plus text) extracts the fields
- No OCR text step in this flow: the cropped image goes straight to the VLM
- The VLMs are called by model name through API clients. The folder docs describe them as foundation models
- YOLO is loaded from a local weights file. No training code in the .py files
- Input: image or PDF uploads, a country route and a model_name. Output: a JSON list with one item per document

### Routes and model choice (router, Model and ENGINE, routers/extract.py lines 15-27; make_route, routers/extract.py lines 29-39)
- Router prefix is /extract. One POST route for each of: uae, oman, kuwait, doha, passport
- Query parameter model_name accepts 6 values: LLAMA-LANGCHAIN, LLAMA-OPENAI, GEMINI-LANGCHAIN, GEMINI-OPENAI, QWEN3-LANGCHAIN, QWEN3-OPENAI
- The ENGINE dict maps each value to langchain_ask_model or AsyncOpenAI_ask_model
- The body field images is a list of uploaded files
- The route calls multiple_extract(model_name, images, country, model_func)
- The AZURE entry in ENGINE is commented out

### Model clients (config_dict, services/llm_engine.py lines 19-51)
- One client per model_name, created once when the module is imported
- Gemini: model "gemini-3-flash-preview", through AsyncOpenAI or LangChain ChatGoogleGenerativeAI
- Qwen: model "Qwen3-VL-4B-Instruct", through AsyncOpenAI or LangChain ChatOpenAI
- Llama: model "Dev-Llama-4-Scout-17B-16E-Instruct", through AsyncOpenAI or LangChain ChatOpenAI
- The three LangChain clients set temperature=0
- API keys and base URLs are set in .env and read with load_dotenv and os.getenv

### Splitting uploads into documents (yolo_split, services/yolo_splitter.py lines 37-58)
- File name ending in .pdf: every page is rendered with pypdfium2 at scale=2
- Other files are decoded as images with cv2.imdecode
- YOLO weights file yolo-multipage-OCR-cls.pt is loaded with ultralytics (lines 8-10)
- Detection thresholds: confidence 0.5 and IoU 0.4 (IoU is the box overlap ratio used to remove duplicate boxes)
- extract_documents (lines 12-35) crops each box, encodes it as JPEG and keeps the YOLO class name
- If no box is found, the whole image is kept with class "doc"

### Filtering crops (inside multiple_extract, services/llm_engine.py lines 171-186)
- yolo_split is called for every uploaded file through asyncio.gather, then the crop lists are flattened into one list
- No crops at all: HTTP 400 "No cropped images found"
- Crops with class "doc" go on to the VLM
- Crops with any other class are written to the skipped_images folder and are not sent to the VLM

### Document type call (inside process_image, services/llm_engine.py lines 134-162)
- DOCUMENT_ANCHORS[country] holds, for each document type, keywords printed on that document (config/document_anchors.py lines 1-42)
- The prompt lists each type with its keywords and asks for JSON: {"document_type": "..."}
- Schema for this call: one required string property, document_type
- If the returned type is empty or is not a key of OUTPUT_DICT[country], the crop is dropped (returns None)
- For uae, all six anchor names (such as license_front) differ from the OUTPUT_DICT names (such as driving_license_front)
- So a uae crop typed with an anchor name fails the OUTPUT_DICT check and is dropped
- optimize_image (shrink to fit 1536 x 1536 px, JPEG quality 80, lines 52-58) exists but its call is commented out

### Field prompt and schema (get_prompt_schema, services/llm_engine.py lines 113-132)
- OUTPUT_DICT[country][doc_type] is one string of field names joined by "|" (config/output_keys.py)
- Each field becomes a JSON schema property of type string or null, with description "Extract <field>."
- Optional syntax name{key:value,,key:value} adds extra schema keys to a field. The current output_keys.py uses plain names only
- Schema title is field_extraction and additionalProperties is False
- Prompt text: "Extract values for: <field names>. If a field is not present, return null for that field."

### Model call (AsyncOpenAI_ask_model and langchain_ask_model, services/llm_engine.py lines 60-111)
- Called up to twice per crop: first for the document type, then for the fields if the type is valid
- The crop is base64-encoded and sent as a JPEG data URI in one user message, after the prompt text
- OpenAI path: chat.completions.create with response_format json_schema (name document_extraction, strict True) and temperature 0
- OpenAI path parses the reply text with json.loads
- LangChain path: model.with_structured_output(schema, strict=True), then ainvoke on a HumanMessage

### Response (inside process_image, services/llm_engine.py lines 163-169; inside multiple_extract, services/llm_engine.py lines 188-193)
- All "doc" crops are processed concurrently with asyncio.gather
- Per document: messageType "success", message "S", document_type, and response holding the field values
- Dropped crops (None) are filtered out
- Nothing left: HTTP 400 "No valid documents found"
- The time of the type call, the field call and the whole batch is printed with time.perf_counter

### Supported documents (OUTPUT_DICT, config/output_keys.py lines 1-42)
- uae, doha and oman: 6 types each (driving licence, residency permit and vehicle registration, front and back)
- kuwait: 5 types (vehicle_registration has no front and back split)
- passport: 6 types keyed by issuing country: indian, pakistan, oman, fillipino, egypt, bangladesh
- Arabic and English values are separate fields, for example name_english and name_arabic in uae
- Field names are not uniform across countries: snake_case in uae, camelCase such as idNo and nameEng in the doha residency permit

### Config and security (app, app.py lines 1-22)
- SSL certificate checking is switched off for the default HTTPS context (line 6) and urllib3 warnings are disabled (line 9)
- SSL_CERT_FILE is set to the certifi bundle path (line 7)
- No authentication on any route in app.py or routers/extract.py
- GET / returns {"status": "Running"}
- routers/uae.py and services/backup (Azure and older Gemini and Qwen engines) are not imported by app.py or routers/extract.py

### Police-report routes (handle_police_report, services/police_docs/police_report_controller.py lines 44-119)
- A second router, pd_router (tag Police_docs), adds POST /sharjah, /abu_dhabi, /uae and /doha (routers/extract.py lines 49-68)
- It accepts one file, saves it under images/ with a random number prefix, and deletes it after processing
- Only PDFs are processed. Other MIME types return an "Unsupported file type" message
- The parser function for that route runs in a thread through run_in_executor
- Between them these parsers use PyMuPDF, Google Cloud Vision OCR and regex. None imports the VLM clients


## 3. Claim intake flow

Code: Experiments/langgraph/claim_intake_poc (claim_intake_flow.py, README.md)

### Type (module docstring, claim_intake_flow.py lines 1-38)
- A LangGraph flow (StateGraph) with two graphs: a file graph run once per file, a claim graph run once per claim
- Nine numbered agents, each a plain Python function with one job
- Only agent 3 (Gemini) and agent 9 (Qwen) call an LLM
- Pre-trained models used as they are: Smogy AI-image detector, MobileNetV2 (frozen), DINOv2, a MiniLM text embedding model
- Trained in this script: one Dense layer for the gate
- The document-type head is loaded from a joblib file, not trained here
- Services: Gemini, Azure Document Intelligence (6 custom models), MongoDB, Qwen on Ollama
- Command-line script; the file defines no web API
- Input: a folder of jpg / jpeg / png files (6 ID card sides plus vehicle photos)
- Output: a printed log, a six-line assessment, and answers to questions given as arguments

### Settings (SETTINGS block, claim_intake_flow.py lines 51-78)
- load_dotenv reads the .env file next to the script: keys, service model ids and private paths are set in .env
- USE_TF = "0" so transformers uses PyTorch only (comment: otherwise it switches TensorFlow to old Keras 2)
- Model names with a default in the code, changeable in .env: facebook/dinov2-base, gemini-3.5-flash-lite, qwen2.5-coder:3b
- Constants: SIZE = 96 (gate input 96 x 96), AI_FLAG = 0.90, IMAGE_TYPES = .jpg, .jpeg, .png
- MongoDB names: database motor_insurance, collection historical_claims
- PLATE_FIELD "Traffic plate number" and CHASSIS_FIELD "Chassis number": field names as defined in the Azure custom models

### Forensic check (ai_detector and forensic_check, claim_intake_flow.py lines 118-127)
- Image loading (load_image, lines 101-102): EXIF rotation fixed with exif_transpose, then converted to RGB
- Blank test: grayscale image, share of pixels brighter than 240; blank when that share is above 0.99
- AI test: transformers image-classification pipeline, model Smogy/SMOGY-Ai-images-detector, labels artificial / human
- ai_score = score of the "artificial" label, rounded to 3 decimals (0 = real photo or scan, 1 = AI-generated)
- phash: perceptual hash (a short fingerprint of how the image looks) from imagehash.phash, kept as a string
- Returns a dict with three keys: blank, ai_score, phash

### Gate training (to_array and train_gate, claim_intake_flow.py lines 133-163)
- Transfer learning (reuse a pre-trained network, train only a new last layer)
- Data: up to 200 ID card images and up to 200 car photos, picked with random.sample after random.seed(42)
- The two training folders come from .env; the code defaults are train/documents and train/vehicles next to the script
- to_array resizes every image to 96 x 96; labels are 0 = document, 1 = vehicle
- Split: train_test_split, test_size 0.2, stratified (same class share in both parts), random_state 42
- The 20% part is passed to fit as validation_data; the script has no separate evaluate call
- Backbone: MobileNetV2, ImageNet weights, include_top=False, frozen with base.trainable = False
- Layers: Rescaling(1/127.5, offset -1) to map 0..255 to -1..1, MobileNetV2, GlobalAveragePooling2D, Dense(1, sigmoid)
- Training: optimizer adam, loss binary_crossentropy, metric accuracy, 3 epochs, batch size 32, saved as vehicle_or_document.keras

### Gate prediction (gate_model loading and gate, claim_intake_flow.py lines 166-173)
- train_gate runs only when vehicle_or_document.keras does not exist (comment: first run only, about 30 seconds on CPU)
- The saved model is loaded once with keras.models.load_model
- gate(path) predicts one number: the probability of "vehicle"
- Above 0.5 the file is a "vehicle", otherwise a "document"; the probability is returned rounded to 3 decimals

### Gemini damage report (gemini client, DamagedPart, DamageReport and damage_report, claim_intake_flow.py lines 179-204)
- Client: google-genai, key set in .env, HTTP retry with attempts=4 (comment: retry when busy)
- Model: GEMINI_MODEL, default gemini-3.5-flash-lite
- Request: the photo bytes with their mime type, plus a text prompt
- Prompt: act as a motor claims assessor, describe only the damage visible in the photo, severity is minor, moderate or severe
- temperature=0, response_mime_type application/json, response_schema=DamageReport (a Pydantic class that fixes the JSON shape)
- DamageReport fields: vehicle, damaged_parts (list of part, damage, severity), overall_severity, summary

### Document type step (DINOv2 and head loading, and doc_type, claim_intake_flow.py lines 210-230)
- Backbone: DINOv2 loaded with AutoImageProcessor and AutoModel in eval mode, run under torch.inference_mode
- Embedding: first token of last_hidden_state, L2-normalised (scaled to length 1), 768 numbers
- Head: a scikit-learn LogisticRegression from a joblib bundle with keys clf, class_names, reject_threshold
- Only coef_ and intercept_ are used, as torch tensors W (6 x 768) and B (6): probs = softmax(emb @ W.T + B)
- Six classes: driving_front, driving_back, resident_front, resident_back, vehicle_front, vehicle_back
- Top probability below the bundle's reject threshold (code comment shows 0.54, fallback 0.5) gives the label "unknown"

### Azure extraction step (azure client, AZURE_MODELS and extract_fields, claim_intake_flow.py lines 236-250)
- Client: DocumentIntelligenceClient, endpoint and key set in .env
- AZURE_MODELS is a dict from document type to its own custom model; the six model ids are set in .env
- extract_fields sends the file bytes with begin_analyze_document(model id, body=bytes) and waits for the result
- Returns a dict of field name to content, taken from the first document in the result

### File graph state and nodes (FileState and node functions, claim_intake_flow.py lines 257-294)
- FileState is a TypedDict (total=False) with keys: path, forensic, kind, damage, doc_type, fields, status, log
- log is Annotated[list, add]: a reducer (merge rule), so new log lines are appended, not replaced
- Each node returns only the keys it adds, plus one log line
- forensic_agent writes forensic; gate_agent writes kind; doc_type_agent writes doc_type
- damage_agent writes damage and status "ok"; extract_agent writes fields and status "ok"
- reject_agent writes status "rejected" (log line: blank image or unknown document)

### File graph routing (after_forensic, after_gate, after_doc_type and the graph wiring, claim_intake_flow.py lines 298-320)
- START goes to forensic_agent
- after_forensic: a blank image goes to reject_agent, any other goes to gate_agent
- after_gate: kind "vehicle" goes to damage_agent, otherwise to doc_type_agent
- after_doc_type: doc_type "unknown" goes to reject_agent, otherwise to extract_agent
- damage_agent, extract_agent and reject_agent each go to END
- Wired with add_conditional_edges on StateGraph(FileState), compiled as file_graph

### Claim graph, state and intake (ClaimState and intake_agent, claim_intake_flow.py lines 332-346; graph wiring, claim_intake_flow.py lines 468-477)
- ClaimState keys: files, results, claim, history, facts, index, assessment, log (same add reducer)
- Five nodes in a straight line: intake_agent, collect_agent, history_agent, rag_agent, assistant_agent, then END
- No conditional edges in this graph; compiled as claim_graph
- intake_agent calls file_graph.invoke once per file, one after another, and stores the finished file states in results
- Its log holds each file name followed by that file's log lines

### Collect (collect_agent, claim_intake_flow.py lines 349-374)
- Builds one claim dict with three keys: documents, damage, flags
- documents: the extracted fields stored under the document type; damage: each Gemini report plus the photo name
- Flag: a file was rejected (blank or unknown document)
- Flag: ai_score at or above AI_FLAG (0.90), text "looks AI-generated"
- Flag: duplicate, when the perceptual hashes of two files differ by fewer than 5 bits
- Flag: one "missing documents" flag that lists every one of the six document types not found in the claim

### History (history_agent, claim_intake_flow.py lines 377-384)
- MongoDB client (lines 326-327): connection string set in .env, serverSelectionTimeoutMS=8000
- Plate comes from the vehicle_front fields (PLATE_FIELD), chassis from the vehicle_back fields (CHASSIS_FIELD)
- Query: $or over vehicle_number and chassis_number, exact match, _id left out of the result
- If neither value was extracted, no query runs and history is an empty list
- The log line uses mask() (lines 109-112): only the last 3 characters of plate and chassis are shown
- Row keys (comment, lines 328-329): claim_id, vehicle_number, chassis_number, claim_date, claim_type, claim_amount, claim_status, damage_details

### RAG facts (RULES, claim_intake_flow.py lines 393-399; inside rag_agent, claim_intake_flow.py lines 407-420)
- RAG (retrieval-augmented generation): fetch the relevant text first, then let the LLM answer from it
- The claim is turned into short text lines called facts, starting with the 5 lines in RULES (comment: made up for this POC)
- Rules cover: all six card sides, two or more past claims, a part claimed before, severe damage, flagged files
- Card fields: one fact per non-empty field, with the document type, field name and value
- Damage: one summary fact per photo and one fact per damaged part (part, damage, severity)
- History: one fact per past claim, plus one fact with the number of past claims found
- Flags: one fact per flag, or a single "flag | none" fact when there are no flags

### RAG embeddings, index and retrieval (embedder, claim_intake_flow.py lines 390-391; embed, claim_intake_flow.py lines 402-404; inside rag_agent, claim_intake_flow.py lines 422-424; retrieve, claim_intake_flow.py lines 427-429)
- Embedding model: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2, run with fastembed TextEmbedding
- embed() returns float32 vectors divided by their norm, so the inner product equals cosine similarity (comment)
- Index: faiss.IndexFlatIP(384), a flat index that compares the question with every fact by inner product
- 384 is the size of one embedding (comment)
- A new index is built for every claim and kept in the state under index
- retrieve(question, facts, index, k=6): embeds the question the same way and returns the 6 closest facts

### Qwen assistant and prompt order (qwen client, ask_qwen, SEARCHES, ASSESSMENT_TASK and assistant_agent, claim_intake_flow.py lines 435-462)
- Client: OpenAI SDK pointed at Ollama's OpenAI-compatible endpoint (address from .env, with a local default), timeout 600 seconds
- Model: qwen2.5-coder:3b by default, temperature 0
- System prompt: use ONLY the facts given, say so if the answer is not in them, do not invent anything
- Prompt order in the user message: the question first, then "Facts:" with one fact per line, then "Now answer, using only these facts."
- Reason in the docstring: a small model answered wrongly with the facts first
- assistant_agent runs the 4 SEARCHES (owner and vehicle details, damage, past claims, flags and rules), 6 facts each, duplicates dropped
- The joined facts and ASSESSMENT_TASK go to ask_qwen in one call; the answer is stored as assessment
- ASSESSMENT_TASK asks for exactly six lines: Customer, Vehicle, Damage, History, Flags, Recommendation
- Recommendation options in the task text: approve, senior assessor review, physical inspection or fraud team, with the rule that applies

### Run, ask and seed commands (run_claim, ask, seed_history and the __main__ block, claim_intake_flow.py lines 483-530)
- Start: images_in (lines 105-106) lists jpg / jpeg / png files in the samples folder, recursively and sorted; exits if none
- Unless the first argument is "seed", run_claim invokes claim_graph on all files and prints the log and the assessment
- run_claim returns the final state, which the questions then reuse
- After the flow, every argument is treated as a question; ask() retrieves 6 facts for it and calls ask_qwen
- First argument "seed": seed_history runs instead of the flow
- seed_history reads plate and chassis from the sample vehicle licence using gate, doc_type and extract_fields
- seed_history exits if plate or chassis is missing
- Otherwise it deletes rows whose claim_id starts with "POC-" and inserts two made-up past claims

### Results on the test claim (Test run and Known limits, README.md lines 355-378)
- (from README) One claim of 8 files: 6 card sides and 2 damage photos, CPU-only laptop; a single small test, not an accuracy study
- (from README) Gate: 77 of 80 held-out images correct after 3 epochs; 8 of 8 claim files routed correctly
- (from README) Document type: 6 of 6 cards correct, confidence 0.93 to 0.99
- (from README) Azure: fields returned for all 6 cards, about 4.5 seconds per card
- (from README) Gemini: both photos described correctly, 3 to 6 seconds per photo
- (from README) History: the 2 practice claims were found
- (from README) RAG: 54 facts indexed, 22 retrieved for the assessment
- (from README) Whole flow: 60 to 90 seconds
- (from README) Qwen 3B: the recommendation matched the rule in 1 of 4 runs; the README names the small LLM as the weak point


## 4. Document type classifier

Code: classification/CNN (train_v2.py, train.py, app.py, TRAINING_GUIDE.md, CODE_REVIEW.md)

### Type (module docstring, train_v2.py lines 1-19; app and classify_pil, app.py lines 17-28)
- Not a CNN, despite the folder name: a frozen DINOv2 image encoder (a Vision Transformer) plus a Logistic Regression head
- Supervised, with one label per image and 6 classes
- Training is a command-line script (train_v2.py); serving is a FastAPI app (app.py)
- Input: an image or a PDF
- Output: a confidence and a class name, or UNKNOWN in place of the class name when the confidence is low

### Data (inside build, train_v2.py lines 99-103 and 114-117; IMAGE_EXTS and EXPECTED_DIRS, train_v2.py lines 42-43; iter_images, train_v2.py lines 51-54)
- 6 folders, one per class: driving_back, driving_front, resident_back, resident_front, vehicle_back, vehicle_front
- Label = position of the folder name in sorted order
- The script stops with an error if the folder names differ from that fixed list (EXPECTED_DIRS)
- Files are read in sorted order; accepted extensions: jpg, jpeg, png, webp, bmp, tif, tiff
- A class with fewer than 20 images stops the script
- Default data folder is CNN/dataset (argument --data-dir, line 189)

### Held-out sets (inside build, train_v2.py lines 105-108 and 139-145; CODE and code_to_label, train_v2.py lines 151-159)
- Held-out = test images that must never be used for training
- Default folders: test_images/edge and test_images/easy (argument --holdout, line 191)
- Every held-out file is hashed with md5 and kept in a lookup table
- Held-out labels come from the file-name prefix: db, df, rb, rf, vb, vf
- A held-out file with an unknown prefix stops the script
- Sizes in the classy_5 run: edge 61 images, easy 30 images (from classy_5.metrics.json)

### Cleaning (inside build, train_v2.py lines 112-126; md5_file, train_v2.py lines 47-48)
- md5 hash of the raw bytes of every file
- Duplicate hash inside the dataset: skipped and counted
- Hash also present in a held-out folder: skipped and counted, so no test image is trained on
- Only byte-identical copies are caught, because the hash is taken over the file bytes
- 286 of 952 dataset files were exact copies (train_v2.py docstring, line 4)
- 582 unique images were left for training in the classy_5 run (from classy_5.metrics.json)

### Feature extraction (DINOv2 loading and get_embedding, train.py lines 12-27)
- DINOv2 base, loaded once at import from the local folder CNN/Models/dinov2-base, in eval mode, on GPU if available
- DINOv2 is never trained here: get_embedding runs under torch.inference_mode (no gradients)
- Input is a file path or a PIL image; EXIF rotation is applied, then it is converted to RGB
- The processor resizes the shortest edge to 256, centre-crops 224x224 and normalises (from Models/dinov2-base/preprocessor_config.json)
- Feature = CLS token (the whole-image summary), L2-normalised (scaled to length 1): 768 numbers
- The same function is imported by train_v2.py (line 40) and app.py (line 5), so training and serving pre-process identically

### Embedding cache (EmbeddingCache, train_v2.py lines 73-95)
- Dictionary from md5 hash to the 768-number vector, stored as float32
- The degraded copy of an image is stored under the key md5 plus "|aug1" (line 131)
- Saved as one .npz file with two arrays, keys and vecs; default path is embeddings.npz inside the data folder (line 200)
- An embedding is computed only when its key is missing; the file is rewritten only when something changed
- save is called at every 50th file of a class, when that file was not skipped (lines 133-134)
- save is also called after each class and after the held-out sets (lines 135 and 146)
- Held-out images are cached the same way, under their md5 (line 141)

### Augmentation (degrade, train_v2.py lines 57-70; inside build, train_v2.py lines 130-132)
- Optional, switched on with --augment: one degraded copy of every unique training image
- Aim stated in the docstring: make a clean scan look like a phone photo
- Resize to a random width of 320 to 519 px, then rotate by -4 to +4 degrees with a grey fill
- Warm colour cast: red channel times 1.08, blue channel times 0.9
- Contrast factor 0.7 to 1.0, Gaussian blur radius 0.3 to 1.2, then JPEG re-save at quality 40 to 69
- Random values come from a seeded generator (seed = position of the image in its class folder)

### Split (grouped_cv, train_v2.py lines 163-174)
- No single train/test split: 5-fold StratifiedGroupKFold with shuffle and random_state 42
- Stratified: the folds keep about the same class mix
- Grouped: the group id is the md5 of the source image, so an image and its degraded copy stay in the same fold
- Only original images are scored; degraded copies are used for training only
- Result: out-of-fold probabilities (each image is predicted by a model that did not train on it)

### Model (inside main, train_v2.py lines 203-221; inside grouped_cv, train_v2.py line 171)
- scikit-learn LogisticRegression on the 768-number vectors, max_iter 5000
- Only C and max_iter are set; solver and class_weight are left at the library defaults
- C (inverse regularisation strength) is swept over 0.3, 1, 3 and 10 (argument --Cs, line 193)
- For each C the script prints CV accuracy, log-loss, threshold and coverage
- The C with the lowest CV log-loss is selected
- The default grid stops at 10 on purpose: the help text says 30 wins on log-loss only by over-sharpening
- Final model: refit with the selected C on all originals plus degraded copies (lines 219-221)

### Threshold choice (pick_threshold, train_v2.py lines 177-184)
- Uses the out-of-fold probabilities; confidence = the highest class probability
- Tries thresholds from 0.20 to 0.95 in steps of 0.01
- Picks the lowest threshold where at least 99.5% of accepted predictions are correct (--target-precision, line 196)
- Also returns coverage: the share of images at or above the threshold
- Falls back to 0.95 if no threshold reaches the target
- The chosen value is saved in the bundle as reject_threshold (line 250)

### Evaluation (inside main, train_v2.py lines 216 and 223-236)
- CV: a per-class classification report on the out-of-fold predictions
- Each held-out folder is scored with the final model: accuracy, confusion matrix, per-class mean confidence, list of wrong files
- auto_accepted = images at or above the threshold; silent_errors = wrong answers at or above the threshold
- classy_5 run: C = 10, CV accuracy 99.3%, CV log-loss 0.054, threshold 0.54, CV coverage 98.8% (from classy_5.metrics.json)
- Edge set: 61 images, 96.7% correct, 57 auto-accepted, 0 silent errors (from classy_5.metrics.json)
- Easy set: 30 images, 100% correct, all auto-accepted (from classy_5.metrics.json)

### Saved bundle (inside main, train_v2.py lines 238-253)
- One joblib file with 5 keys: clf, class_names, model_name, reject_threshold, meta
- meta holds the UTC time, library versions (sklearn, transformers, torch), C, CV accuracy, CV log-loss, threshold, coverage and held-out results
- meta also holds dataset_md5: one md5 over all sorted training file hashes
- Two side files: .metrics.json (the meta) and .manifest.json (every training file with its md5)
- TRAINING_GUIDE.md describes the older classy_3 run (threshold 0.57); app.py now loads classy_5

### Serving: startup (module-level setup, app.py lines 5-17)
- FastAPI app titled "Motor Document classification", version 0.1
- Loads the bundle CNN/classy_5.joblib at import and takes clf and class_names from it
- Stops with FileNotFoundError if the bundle file is missing
- Importing get_embedding from CNN.train also loads DINOv2 at import
- REJECT_THRESHOLD is hard-coded to 0.8 (line 10); the bundle's stored threshold is not read

### Serving: input handling (inside classify, app.py lines 45-51; pdf_to_images, app.py lines 31-37)
- POST /classify takes one uploaded file
- File name ending in .pdf: every page is rendered with PyMuPDF get_pixmap at its default resolution, as an RGB image
- That default is 72 dpi (from CODE_REVIEW.md); no dpi or zoom is passed in the code
- Any other file is opened as an image with PIL
- The type check uses the file name only, not the file content
- app.py has no authentication, no upload size limit and no try/except around bad uploads

### Serving: prediction and response (classify_pil, app.py lines 19-28; health and classify, app.py lines 40-55)
- Embedding, then predict_proba; confidence = the highest probability, rounded to 4 decimals
- Confidence 0.8 or higher: the class name. Lower: UNKNOWN
- The needs_review and per-class scores fields are commented out
- One image or a one-page PDF: flat JSON with file, prediction, confidence
- Multi-page PDF: file plus a results list with page (starting at 1), prediction, confidence
- GET /health returns the status, the class list and the threshold

### Earlier script (build_dataset and train, train.py lines 30-54; module docstring, train_v2.py lines 3-11)
- train.py: one stratified 75/25 split (random_state 42) with no duplicate removal
- LogisticRegression with max_iter 2000 and the default C
- Its bundle held only clf, class_names and model_name: no threshold and no metrics
- With that split, 47% of the test images had an exact copy in training (from CODE_REVIEW.md)
- train_v2.py lists its fixes: de-duplication, held-out exclusion, grouped CV, C sweep, augmentation, stored threshold, cache, metrics files
- CODE_REVIEW.md reviewed an older app.py (threshold 0.0, bundle classy_2); the current file uses 0.8 and classy_5


## 5. Claim forensics API

Code: Forensics/Forensic_API_11_12 (main.py, README.md, requirements.txt), Forensics/Forensic_API_04_11 (main.py, README.md)

### Type (main.py lines 1-11; README.md lines 3-11 and 86)
- A FastAPI service with one endpoint that runs three checks on every image or PDF page
- Blank page and duplicate checks are rules: a white-pixel count and a perceptual hash comparison
- The AI-generated check uses a pre-trained Hugging Face image classifier, Smogy/SMOGY-Ai-images-detector; nothing is trained here
- README.md describes that model as a Swin model with a CC BY-NC 4.0 (non-commercial) licence
- Input: one or more images or PDFs in one request. Output: JSON with one entry per image or page

### Startup and config (main.py lines 6-11 and 63-64; requirements.txt)
- The model is loaded once at import with the transformers pipeline for image-classification (line 10)
- All Python warnings are silenced (line 8)
- Running python main.py starts uvicorn on port 8000, listening on all network interfaces
- main.py has no authentication, no logging and no upload size limit
- requirements.txt pins exact versions, for example fastapi 0.115.12, transformers 4.52.4 and torch 2.7.0, tested on Python 3.11
- The first start downloads the model, about 330 MB (from README.md)

### Input handling (process, main.py lines 57-61)
- POST /analyze takes a list of uploads in the form field files
- The schema marks each list item as a binary string (json_schema_extra)
- Each upload goes through render_pages and all images are merged into one dict keyed by name
- Keys are file names, so two uploads with the same name would overwrite each other

### File type check and PDF rendering (render_pages, main.py lines 29-42)
- The whole upload is read into memory; no temporary files are written
- PDF test: the marker %PDF- appears in the first 1024 bytes
- Not a PDF: opened with PIL and converted to RGB; the key is the file name
- If PIL cannot open it: HTTP 400 saying the file is not an image or PDF
- PDF: every page is rendered with PyMuPDF at 2x zoom (Matrix(2,2)) into an RGB image
- Page key: file name, then _page_ and the page number from 1, with spaces replaced by underscores

### Blank page check (detect_blank, main.py lines 13-17; used at lines 47-49)
- The image is converted to greyscale
- OpenCV threshold at 240: brighter pixels count as white
- white_ratio = white pixels divided by all pixels
- The page is blank when white_ratio is above 0.99
- A blank page skips the other two checks; its ai_label, ai % and duplicate fields hold "-"

### AI-generated check (process_response, main.py lines 50-52)
- The PIL image goes straight into the pipeline; main.py does no resizing or normalising itself
- top_k=1: only the best label and its score are kept
- ai_label = the label text; ai % = the score times 100 with no decimals and a % sign
- The labels are artificial or human (from README.md)
- No threshold in the code: the top label is reported as it is
- The percentage belongs to the label shown next to it (from README.md)

### Duplicate check (duplicate_check, main.py lines 19-27; hash at line 53)
- pHash (perceptual hash: a fingerprint that stays close when the image changes a little) with hash_size 16, so 256 bits
- Computed only for non-blank pages
- Every non-blank page is compared with every other non-blank page of the same request
- Distance = number of differing bits; two pages match when it is below 12
- Result per page: UNIQUE, or "DUPLICATED: It's similar to" followed by all matching names
- Nothing is stored between requests, so duplicates are found only inside one request

### Output (process_response, main.py lines 44-55)
- One JSON object: each key is an image name or a page key
- Each value has 4 fields: blank (true or false), ai_label, ai %, duplicate
- The duplicate field is filled in after the loop, once all hashes are known (line 54)
- The folder has no test or evaluation code

### Earlier versions (Forensic_API_04_11/main.py lines 9-118; its README.md)
- The AI check was a local DenseNet121 checkpoint with 3 classes (ai, real, others); only the class name was returned
- Its pre-processing was written out: resize 256, centre crop 224, ImageNet mean and std normalisation
- PDFs only: every upload was opened as a PDF, and pages were saved as PNG in a temporary folder and read back
- Duplicate rule: default hash size (8, so 64 bits), distance below 5, compared with earlier pages only, so only the later copy was flagged
- Response: status, a summary with counts, and a results list (Document, Page, Status, Similar To, Forensics)
- It logged to the console and a log file; no files gave HTTP 400, any other failure HTTP 500
- Its README is older than its code: it names different model and log files


## 6. Clause recommender

Code: PNC/08_09_2026 (app.py, pkl format/recommender.py, streamlit/streamlit_app.py, Workbook.ipynb, ARM/insurance_arm_complete.py, ARM/api.py)

### Type (app.py lines 1-11 and 127)
- FastAPI service that recommends insurance clauses for a business activity
- Two separate answers: a historical one (pandas counting and scoring of past records) and an LLM one (Gemini)
- Pre-trained sentence-embedding model all-MiniLM-L6-v2 plus FAISS (vector search library) find similar activities
- app.py trains nothing: the embedding model and the LLM are used as they are
- Input: a JSON payload with business description, property location and existing clauses
- Output: clauses in three levels (Highly_Recommended, Review_Required, Optional), each with a confidence and a reason

### Data loading (load_data, app.py lines 132-139)
- POST /load_data receives a JSON file and keeps it in a global variable named payload
- Payload keys the code reads: FILENAME, BUSINESS_DESCRIPTION, PROPERTY_LOCATION, EXISTING_CLAUSES, TOP_N_RECOMMENDATIONS, LLM_MODEL
- The CSV at FILENAME is read with pandas (encoding cp1252) into a global DataFrame named data
- Columns used: TPI_UW_YEAR (underwriting year), AC_DESC (activity description), CLAUSE_DESC (clause name)

### Cleaning and counting (preprocess, app.py lines 99-108)
- Strips leading and trailing spaces from AC_DESC and CLAUSE_DESC
- Keeps only rows whose AC_DESC equals the business description exactly
- OCCURENCY = number of rows for each (year, clause) pair
- Keeps TPI_UW_YEAR, CLAUSE_DESC, AC_DESC, OCCURENCY and drops duplicates: one row per year and clause
- REASON text is built as "In (year), (clause) was used (n) times"
- Returns the empty table early when no row matches, before OCCURENCY and REASON are added (line 103)

### Scoring and levels (calculate_scores and assign_level, app.py lines 110-125)
- YEAR_SCORE = year divided by the latest year in the table
- OCCURENY_SCORE = occurrence count divided by the highest count in the table
- HYBRID_SCORE = YEAR_SCORE multiplied by OCCURENY_SCORE (a product, not a weighted sum)
- Two cut-offs taken from the scores themselves: the median (quantile 0.50) and the 99th percentile (quantile 0.99)
- At or above the 99th percentile: Highly_Recommended. At or above the median: Review_Required. Below the median: Optional
- Sort order, all descending: level, HYBRID_SCORE, OCCURENCY, TPI_UW_YEAR (SORT_COLUMNS, lines 14-18)

### Similar-activity fallback (encoding_similarity, app.py lines 87-97; extract_info, lines 147-162)
- Runs only when the exact-match table has fewer than 30 rows
- With zero exact-match rows the fallback is not reached: calculate_scores reads OCCURENCY (line 112), a column the early return in preprocess never created (read from the code, not run)
- All unique AC_DESC values are embedded and added to a FAISS IndexFlatL2 (exact search by L2 distance), rebuilt on every call
- The search returns TOP_N_RECOMMENDATIONS + 1 nearest activities; similarity = 1 / (1 + distance), rounded to 2 decimals
- Only the activity names are used afterwards; the similarity value does not enter the score
- Rows of the similar activities are scored together, then moved down one level: Highly_Recommended becomes Review_Required, Review_Required becomes Optional
- One row per clause is kept, the reason lists the similar activities, and clauses already Highly_Recommended from the exact match are removed

### LLM prompt and output parsing (prompt, app.py lines 35-85; ai_info, lines 174-196)
- POST /AI_response calls Gemini through the google-genai client; the model name is read from payload key LLM_MODEL, the API key is set in .env
- Prompt role: senior property underwriter for commercial property insurance
- The prompt carries the business description, property location and existing clauses; the historical results are not passed in
- Prompt rules: suggest only clauses that are missing, no Liability, Marine, Motor or Financial Lines clauses, three categories, maximum 10 in total
- Structured output: response_mime_type application/json with the Pydantic schema AIRecommendation (three lists of clause, confidence, reason; lines 25-33)
- No temperature is set. Output that cannot be parsed raises HTTP 500; a Gemini APIError raises HTTP 503

### API endpoints (app.py lines 127-200)
- GET /health returns a connected message
- POST /load_data must be called first: /historical_response reads the globals payload and data, /AI_response reads payload
- POST /historical_response returns a dict keyed by level; each item has clause, confidence (HYBRID_SCORE rounded to 3 decimals) and reason
- Levels with no rows are left out of the response
- POST /AI_response returns the parsed Gemini answer as a dict with the same three levels
- Started with uvicorn on port 8085

### Stored recommender: scores and index (ClauseRecommender.fit, pkl format/recommender.py lines 26-81)
- A separate class version that computes everything once and can be saved to a pickle file
- Drops rows missing TPI_UW_YEAR, AC_DESC or CLAUSE_DESC, then strips spaces
- Per (activity, clause) pair: frequency = row count, latest_year = last year the clause was used
- frequency_score = min-max scaling inside each activity (1.0 when all counts are equal)
- `recency_score = max(0, 1 - 0.1 * (global latest year - latest_year))` and `final_score = 0.6 * recency_score + 0.4 * frequency_score`
- Unique activity names are embedded, L2-normalised and added to a FAISS IndexFlatIP (inner product, which equals cosine similarity on normalised vectors)

### Stored recommender: lookup and storage (recommend, save, load, update_data, pkl format/recommender.py lines 83-267)
- Level 1: case-insensitive exact match of the input against the known activity names
- Level 2: the single nearest activity from FAISS (k=1), accepted when cosine similarity is at least similarity_threshold (default 0.5); otherwise an empty result with a message
- Clauses of the matched activity are sorted by final_score, latest_year, frequency, all descending; top_k default is 5
- Level 2 only: final_score is multiplied by the similarity
- save pickles the state with the index passed through faiss.serialize_index; load rebuilds it with faiss.deserialize_index and reloads the embedding model
- update_data appends new rows to the stored history and runs fit again, so scores and index are rebuilt in full

### LLM ranking of candidates (Workbook.ipynb cells 14-28 and 33-42)
- Notebook experiment only; app.py does not contain this flow
- Cells 17-18: Gemini (models/gemini-2.5-flash-lite) reads the full activity list and a free-text business description, and is asked for the top 3 activity names, copied exactly (schema ActivityResponse)
- Cells 19-22: rows of those activities are grouped per clause; `FINAL_SCORE = 0.7 * OCC_SCORE + 0.3 * RECENCY_SCORE` (count / highest count, latest year / overall latest year)
- Cells 24-25: clauses already on the policy are removed (upper-case, trimmed comparison); the top 20 by FINAL_SCORE become the candidates
- Cells 27-28: a second prompt lists the candidates with score, occurrence and activities; the LLM may only sort them into Highly Recommended, Recommended or Optional, with one reason each
- Cells 33-41: retrieve_similar_activities searches a FAISS IndexFlatIP (normalised all-MiniLM-L6-v2 embeddings), top_k 5
- The indexed text per activity is its name, its typical clauses and up to 10 long clause descriptions (cell 34 overwrites the shorter text of cell 33)
- The retrieved activities are only displayed (cell 41); cell 42 goes on with the activities picked by the LLM

### Streamlit UI (streamlit/streamlit_app.py lines 21-170)
- Embedding model cached with st.cache_resource, CSV cached with st.cache_data
- Sidebar: activity select box, slider "Top N Recommendations (Fallback)" (1 to 20, default 5), sort-by select box (OCCURENCY, TPI_UW_YEAR, HYBRID_SCORE; default HYBRID_SCORE)
- Level rule differs from app.py: the highest distinct value of the sort-by column is Highly Recommended, the second highest is Review Required, the rest Optional
- Fallback starts below 50 rows; its search query is a hardcoded activity name, not the selected activity (line 131)
- Results are de-duplicated on CLAUSE_DESC and shown in three tabs, one per level
- Table columns: Sr, Clause Description, Underwriting Year, Occurrence Frequency, Score, Summary

### Association-rules version (run_complete_pipeline, ARM/insurance_arm_complete.py lines 581-654; ARM/api.py lines 94-402)
- Separate version built on mlxtend Apriori (finds clause sets that often occur together) and association_rules; it uses no embeddings and no LLM
- One transaction (basket) = clauses sharing year, activity and an occurrence index (cumcount inside each year, activity, clause group); one-hot encoded with TransactionEncoder (lines 97-176)
- Script settings: min_support 0.05 (a clause set must be in at least 5% of transactions), max_len 3, confidence at least 0.2, no lift cut-off (Workbook.ipynb cell 88 runs it with 0.03 and 0.15)
- Rule score: `0.40 * confidence + 0.35 * lift + 0.15 * support + 0.10 * coverage`, each normalised to 0 to 1 first (calculate_composite_score, lines 332-380)
- Pipeline recommendation: a rule applies when all its "if" clauses are in the activity's latest-year clauses (get_recommendations, lines 387-531)
- Pipeline score: `rule score * (1 + 2 * recent count / highest recent count + total count / highest total count)`, counts of the recommended clause inside the activity (line 466)
- The pipeline writes three pickle files (rules, cleaned data, original data, lines 633-639); api.py loads them at startup
- api.py serves POST /recommend, GET /recommend/{activity} and POST /recommend/batch
- api.py has its own quick_recommendation_api (lines 340-402): a rule applies when any "if" clause is present, and clauses the activity already has are skipped


## 7. Vehicle damage detection API

Code: Experiments/YOLO/vehicle-damage-detection-api-dev_V11 (main.py, video_upload/process_video.py, video_upload/car_view.py, image_upload/image_car_view.py, process_claim/p2_claim_process.py, process_claim/p2_main_model.py, ai_score/number_plate_detect.py, ai_score/car_color_model.py, ai_score/ai_car_cost.py, Dockerfile, Jenkinsfile.build, Jenkinsfile.deploy)

### Type (app and load_models, main.py lines 31-71)
- FastAPI service with four POST routes; a pipeline of several models, not one model
- Custom weights, training not in this folder: EfficientNet-B3 car-view classifier, two damage models, one car-part detector
- Other local weight files, origin not stated in the code: number-plate detector and YOLOE (used to find the car outline)
- Library model: EasyOCR (open-source text reader) for the plate text
- LLMs called over the network: Gemini (colour, brand, real-photo check) and Qwen3-VL-4B-Instruct (repair cost)
- Input: a base64 video or a survey id. Output: missing car views, damage rows with cost, four rule checks

### Endpoints and input handling (VideoData and ProcessData, main.py lines 33-39; decode_and_save_video, upload_video, upload_image and get_score, main.py lines 76-249)
- Four POST routes: /upload/ (video), /image_upload/, /process_claim/ and /Ai_Score/
- Route functions: /upload/ is decode_and_save_video, /process_claim/ is upload_video, /image_upload/ is upload_image, /Ai_Score/ is get_score
- /upload/ takes session_id and video_base64; the other three routes take surveyId and company
- No route has a login check; CORS allows all origins, methods and headers (main.py lines 55-61)
- The active code raises no HTTPException; /Ai_Score/ returns an `error` message when the org_view folder is missing (main.py lines 177-178)
- video_base64 must start with "data:"; only the text after the comma is decoded
- /image_upload/ downloads the survey's jpg, jpeg and png documents from an external survey API (get_all_images, image_upload/car_view_from_image.py lines 43-65)
- /process_claim/ downloads them again into `temp_image_upload/<last 4 characters of surveyId>/get_image` (get_all_images, get_images.py lines 57-72)
- /upload/, /image_upload/ and /Ai_Score/ share `claim_images/claim_<last 4 characters of the id>`; /upload/ deletes an existing one first

### Frame sampling for video (process_video, video_upload/process_video.py lines 12-58)
- The base64 text is decoded in 8192-character chunks into `temp_videos/org_video_<session_id>.mp4` (main.py lines 118-126)
- The file is opened with decord (video reading library) VideoReader on CPU
- Frame rate comes from get_avg_fps; if it is 0 the code uses 25
- frame_interval = int(fps * 1), so one frame is saved per second of video
- Frames go from RGB to BGR and are saved with OpenCV as `orig_other_<3-digit count>_<HHMMSS>.jpg` in the org folder
- The video file is deleted after the frames are saved

### Car-view classification (model setup and process_image, video_upload/car_view.py lines 15-34 and 91-183; model setup and process_image, image_upload/image_car_view.py lines 21-78)
- Model: timm (PyTorch image model library) efficientnet_b3 with 8 output classes, created with pretrained=False
- Weights: model/Final_EfficientNet_Car_Views_Detction_V2.pth, loaded with load_state_dict (custom weights, training not in this folder)
- The 8 views: Back, Back Left, Back Right, Front, Front Left, Front Right, Left, Right
- Preprocessing: resize to 300 x 300, ToTensor, normalise with mean [0.485, 0.456, 0.406] and std [0.229, 0.224, 0.225]
- Softmax turns the 8 scores into probabilities; the top view and its probability are kept for each image
- main.py line 70 also passes the same .pth file to YOLO(); that object arrives as model_name and is never used for prediction

### Selection of views (final_image and car_view, video_upload/car_view.py lines 36-47 and 298-333; data_processing and image_car_view, image_upload/image_car_view.py lines 81-151)
- Video route: every saved frame is classified; final_image keeps the highest-confidence frame for each view
- process_image has a threshold=0.95 argument, but its body never uses it, so no confidence cutoff is applied
- Image route: data_processing keeps the highest-confidence image per view and labels the remaining images other_1, other_2 and so on
- Each listed file, in the image route also the other_N files, is copied from org to org_view as `orig_<label>_<HHMMSS>.jpg`
- Each copy is uploaded to the survey API (rename_and_copy_file, video_upload/rename_copy.py lines 18-50; send_image, send_image.py lines 16-28)
- Both routes return a dictionary of the 8 views: 1 means found, 0 means missing
- video_upload/image_perfect_view.py (frame-order logic) is imported by image_car_view.py, but its final_image is never called

### Car-part detection (load_model and get_parts_predictions, process_claim/p2_main_model.py lines 88-119; parts_class_map, process_claim/p2_main_model.py lines 45-69)
- /process_claim/ order: download images, run_all_model, upload overlays, build table with costs, post JSON (claim_process, process_claim/p2_claim_process.py lines 243-279)
- Weights: model/my_Final_car_parts_V2_date29_08.pt (custom weights, training not in this folder)
- Loaded as an Ultralytics model through SAHI (runs the detector on overlapping image tiles, then merges the results), confidence threshold 0.5
- Tiles of 800 x 800, overlap ratio 0.1, match threshold 0.5 on IOU (box overlap score), plus one full-image pass
- parts_class_map folds 23 class ids into 15 part names, for example Hood, Front Bumper, Back Door, Wheel and Object
- Only the box and name of each part are kept, cached once per image (inside run_all_model, lines 168-172)

### Damage detection (damage_model_paths and damage_class_unified, process_claim/p2_main_model.py lines 20-42; inside run_all_model, process_claim/p2_main_model.py lines 254-315)
- Two weight files are in use and both run on every image: model/Yolo11_13oct.pt and model/car_damage_data_V3_model_5.pt
- Four other damage weight paths are commented out; the two in use are custom weights, training not in this folder
- Class names the code maps to Yolo11_13oct.pt ids 0 to 5: crack, dent, glass_shatter, lamp_broken, scratch, tire_flat
- Class names the code maps to car_damage_data_V3_model_5.pt ids 0 to 3: glass_shatter, dent, scratch, smash
- Same SAHI settings as the parts model: confidence 0.5, 800 x 800 tiles, overlap 0.1, IOU threshold 0.5, plus a full-image pass
- A mask is read for each prediction; fallbacks are its polygon, then its box (_get_obj_bool_mask, lines 186-252)

### Car outline filter (inside run_all_model, process_claim/p2_main_model.py lines 178-184, 262-304 and 332-374)
- YOLOE (an Ultralytics model that takes class names as text) is loaded from model/yolo_e_seg-model.pt with the single class "car"
- It predicts with conf=0.3 and imgsz=640
- Each car mask becomes a polygon; a box is used when there are no masks
- Only the car whose centre is nearest to the image centre is kept
- A damage prediction stays only if at least 90% of one of its mask contours lies inside that car polygon
- If YOLOE fails to load or finds no car, damage predictions are not filtered

### Matching damage to parts (inside run_all_model, process_claim/p2_main_model.py lines 376-498)
- The centre point of each damage box is tested against every part box (is_point_in_bbox, lines 97-100)
- The damage is assigned to every part box that contains the centre; with no match it goes to "Other"
- If the image has no detected parts, all its damage goes to "Other"
- Each entry stores part name, damage name and confidence as a percentage rounded to 2 decimals
- Per image, each damage model is scored by the pixel area of the union of its damage masks (lines 376-400)
- The model with the larger area is kept for that image; images with no damage are dropped (lines 469-498)

### Damage table (dic_to_dataframe, process_claim/p2_claim_process.py lines 85-190)
- One row per damage entry: surveyId, imgName, damageType, partName, confidenceScore, partCategory and partQuantity (always 1)
- Severity: scratch is 1 (minor), dent is 2 (moderate); crack, glass_shatter, lamp_broken, tire_flat and smash are 3 (severe)
- damageType is then renamed: crack and smash become "Crack"; glass_shatter, lamp_broken and tire_flat become "Other"
- partAction: "replace" for glass, lights, mirrors and wheel; "repair" for bumpers, doors, hood, trunk and tailgate; otherwise "Other"
- partId comes from a fixed dictionary of 16 names, from Other = 0 to Object = 15
- Only the highest-confidence row is kept for each damageType and partName pair

### Cost estimation with the LLM (llm, analyze_car_imageAI and analyze_car_folderAI, ai_score/ai_car_cost.py lines 11-85; inside dic_to_dataframe, process_claim/p2_claim_process.py lines 169-184)
- LLM: Qwen3-VL-4B-Instruct, called through LangChain ChatOpenAI with a custom base_url (an OpenAI-compatible server); no temperature is set
- Every downloaded image is sent as base64 with one text prompt
- The prompt asks for JSON only: color, model, damage_type, part_name and cost (an integer in QAR)
- The reply is parsed with json.loads; an image with invalid JSON or an error is skipped
- The cost is joined to damage rows by image name as partPrice; rows from one image share one cost
- cost_estimation.py (Gemini gemini-2.5-flash, temperature 0.2) is in the folder, but no module imports it

### Number-plate detection, OCR and blurring (detect_and_blur_number_plates, ai_score/number_plate_detect.py lines 8-76; inside get_score, main.py lines 180-189)
- Input: every image in org_view. Weights: model/license_plate_detector.pt, run on CPU through SAHI
- Settings: confidence 0.1, tiles of 1200 x 1200, overlap 0.1, IOU match threshold 0.1, plus a full-image pass
- Each plate box is cropped and read with EasyOCR (English only, CPU); texts are upper-cased and collected in a set
- The box is then Gaussian-blurred; kernel size is max(15, (box width // 5) * 2 + 1)
- Blurred images are saved to org_blur as `<name>_blurred.jpg`

### Plate match rule (inside get_score, main.py lines 191-230)
- api_json reads the recorded plate number (field esrPlateNo) from the survey API (ai_score/number_plate_detect.py lines 81-94)
- Only digits are compared: the digits of each OCR text against each digit group of the recorded plate
- Equal digits score 100; a pair where one string contains the other is not scored
- Any other pair is scored with rapidfuzz fuzz.ratio (string similarity from 0 to 100); the best score is kept
- Rule 3, "Vehicle Number Plate Verification": ruleResult is "Y" when the score is 75 or more

### Colour, model and authenticity checks (get_car_colors_from_folder, ai_score/car_color_model.py lines 157-313)
- Input: the blurred images in org_blur (main.py line 233)
- LLM: Gemini gemini-2.5-flash-image-preview through the google.genai client; no temperature is set
- Two calls per image: one asks for a colour list and the brand (parsed with regex), one asks "Real" or "AI-generated"
- Rule 1, colour: share of images that agree with the most common colour; "Y" above 75%
- Rule 2, model: most common brand against vehicle_type_english from the survey API, scored with rapidfuzz partial_ratio; "Y" above 75
- Rule 4, authenticity: share of images answered "Real"; "Y" at 75% or more

### Response format (inside get_score, main.py lines 221-249; inside decode_and_save_video, upload_video and upload_image, main.py lines 139-164)
- /upload/ and /image_upload/ return one message string that contains the 8-view dictionary
- /process_claim/ returns "Claim Status <surveyId> : Processed"; the damage rows are posted as JSON to the survey API (send_json, send_json.py lines 12-26)
- Overlay images of the kept results (damage masks coloured by damage type) are uploaded with a dmg_ prefix (send_masked_image, process_claim/p2_claim_process.py lines 193-232)
- /Ai_Score/ returns a list of four rule objects in this order: plate, colour, model, authenticity
- Each rule object has surveyId, ruleId, ruleDesc, ruleResult (Y or N), ruleScore (always 0), ruleAccuracy and ruleRemarks
- The same list is also posted to the survey API (send_ai_score_json, ai_score/ai_json.py lines 12-30)

### Deployment (Dockerfile lines 1-9; Jenkinsfile.build lines 11-61; Jenkinsfile.deploy lines 4-58; deploy/docker_steps.sh lines 1-7)
- Dockerfile: python:3.11-slim base, apt installs build tools, ffmpeg, libsm6 and libxext6, then pip installs requirments.txt
- The container starts uvicorn main:app on port 8005; running main.py directly uses port 7094
- Jenkinsfile.build: checks out the dev branch, reads app.properties and builds the Docker image
- The image is tagged with the build number and pushed to a private registry; then the deploy job is triggered
- Jenkinsfile.deploy: only a "qa" environment; it fills placeholders in deploy/docker_steps.sh and runs the script on the QA server over SSH
- docker_steps.sh pulls the image, stops and removes the old container, and starts the new one with port 8005 published


## 8. Trade licence V2

Code: Trade_license/Anoud_fastpai_apps/apps/TradeLicense_V2 (main.py, trade_app_v2.py, README.md, requirements.txt); hub entry Trade_license/Anoud_fastpai_apps/main.py with core/middleware.py

### Type (imports and OCR setup, main.py lines 1-12)
- A FastAPI service for UAE trade licence PDFs with two routes: GET /health and POST /analyze
- OCR plus hand-coded rules: regex on text lines and position rules on OCR boxes. Nothing is trained in this code
- OCR is RapidOCR on onnxruntime: its default text detector plus the recogniser file arabic_PP-OCRv5_rec_mobile.onnx (reads Arabic and English)
- No LLM and no cloud service is called in main.py
- Input: one PDF upload. Output: JSON with `source_file` and two views of the same values, `finance` and `gi`
- Run alone with `python main.py`, it serves on port 8000 (line 618)

### Input handling and rendering (extract_endpoint, main.py lines 601-616; render_pages, main.py lines 52-55)
- POST /analyze takes one multipart form field named `file`
- File name not ending in .pdf: 400 "Only PDF files are supported". Empty file: 400 "File is empty"
- PyMuPDF opens the PDF from bytes and renders only the first 2 pages (`doc.pages(stop=2)`)
- Render resolution is 100 DPI; each page becomes a numpy image array (`page_image`, lines 48-50)
- No text layer is read: every PDF, digital or scanned, goes through OCR
- A PDF with no pages raises ValueError "PDF has no pages" (line 139), returned as a 500

### OCR (ocr_page, sharper_reading, fix_llc_dots and ocr_pdf, main.py lines 97-147)
- One engine object is created at import: `RapidOCR(rec_model_path=REC_MODEL)` (line 12)
- The pages are read at the same time in a ThreadPoolExecutor (a pool of threads), one worker per page
- `return_word_box=True` also returns the position of every letter, used for boxes that mix Arabic and English
- Each OCR box becomes a `Span` (lines 33-40): text, x1 and x2 as fractions of page width, y1 and y2 in pixels, confidence 0 to 1
- Page 2 y values are shifted by the height of page 1, so both pages form one tall page
- Boxes with "LLC" are read again from a 300 DPI render; the new text is kept only if it has the same letters and more dots (`fix_llc_dots`, lines 126-132)

### Arabic handling (english_of_mixed_box, main.py lines 79-94; arabic_label, main.py lines 24-31)
- `remove_arabic` (line 16) strips Arabic characters by Unicode range, so no Arabic text reaches the rules
- An Arabic-only box is kept with empty text; the ocr_page docstring says layout rules measure gaps between printed lines
- An Arabic-only label for email, mobile, phone or fax is replaced by its English word (`ARABIC_LABELS`, lines 18-22)
- The label lookup reverses the text first: the recogniser returns Arabic letters in visual left-to-right order (docstring)
- Mixed box: `arabic_region` (lines 63-76) finds the largest group of Arabic letters; the parts left and right of it are read again, recognition only
- A re-read part must be wider than 1.5 text heights and score at least 0.5 to be used

### Keyword rules for one-line fields (KEYWORD_RULES, find_by_keyword, keyword_fields and license_type_from_list, main.py lines 281-317)
- `spans_to_lines` (lines 151-166) joins boxes whose vertical centres are within 10 px into one text line, left to right
- 7 fields: license_no, company_name, license_issue_date, license_expiry_date, registration_no, email, license_type
- Each rule has label keywords, a value regex and an optional skip regex; the first line with a label followed by a matching value wins
- license_no: "LIC-letters-digits" or up to 4 letters plus 3 to 10 digits; lines with "main licence" or "unified licence" are skipped
- `DATE` (line 274) accepts day-month-year, year-month-day and "day month-name year"; the date is returned as printed
- email is lower-cased and returned as a list; license_type falls back to "commercial, trading, industrial or professional licence" found on any line

### Company name and phone numbers (full_company_name, main.py lines 330-343; phone_numbers, main.py lines 345-353)
- company_name starts as the text after a "trade name" or "company name" label on one line
- `full_company_name` then adds English lines printed directly above or below the value box, for names printed over several lines
- A line is added when its gap is under 0.3 text heights, it overlaps the box horizontally and nothing is printed to its left (`touching_line`, lines 319-328)
- Phone numbers are taken only from lines with a label word: telephone, phone, tel, fax, mobile or mob
- `phonenumbers.PhoneNumberMatcher(line, "AE")` finds them; output is E.164 (international format starting with +), duplicates removed, order kept

### Layout helpers and confidence gates (value_box, label_value and rows_below, main.py lines 219-252)
- `CONF_MIN = 0.85` (line 170): an OCR box below this confidence is not trusted as a value
- `LEFT_HALF = 0.5` (line 171): a value box must start in the left half of the page, where bilingual forms print English
- `value_box` takes only the nearest box to the right of a label on the same row, never a farther one
- `is_value` (lines 196-200): starts with a capital or digit, has a word of 3 or more letters, and does not end like a label
- `rows_below` collects the lines under a heading until a stop label or a blank gap above 3 text heights
- Before the layout rules run, boxes are sorted top to bottom, then left to right (inside `extract_fields`, line 534)
- The JSON response has no confidence score; confidence is used only inside the rules

### Legal type, authority and emirate (legal_type, issuing_authority and issuing_emirate, main.py lines 357-410)
- legal_type: the value of a "legal form", "legal status" or "legal type" label, from its own box or the box beside it
- An OCR spelling fix rewrites variants such as "Liabilty" to "Liability" (line 361)
- issuing_authority looks only at boxes in the top 20% of page 1 (`HEADER_ZONE = 0.20`, line 373)
- `AUTHORITIES` (lines 365-371) maps 5 regex wordings to fixed names, for example "Department of Economy and Tourism" and "Jebel Ali Free Zone Authority"
- Fallback: a confident English header box containing department, authority, municipality, free zone or ministry
- issuing_emirate: 7 emirate regexes, counted only inside 3 wordings: "Government of X", "X economic or unified licence", "X business center"

### Activities (nature_of_business, activity_lines, split_pipe_paragraph and join_wrapped_lines, main.py lines 421-467)
- Starts at an "Activities" heading (`ACTIVITY_HEADER`, line 413) that has no text after it and no English box to its right
- `activity_lines` reads the rows below until a stop label (`ACTIVITY_STOP`); a name box must start in the left 35% of the page
- A row is "marked" when it also shows a 6 to 8 digit code or a status word such as active or cancelled (`ACTIVITY_MARK`)
- A list printed as one paragraph "A | B | C" is joined and split on "|" (`split_pipe_paragraph`)
- In that paragraph, a vertical gap taller than one text line means OCR missed a line; the activity around it is dropped
- Otherwise, in a marked list, a line without a mark is added to the activity above (`join_wrapped_lines`); leading bullets are stripped

### Address (address, address_parts, boxes_under, second_line and plain_number, main.py lines 474-524)
- Step 1: English text on the "Address" line, either after the label in its own box or in the box beside it
- Step 2, when "Address" is only a heading: collect address parts printed under or beside it
- Part: the nearest text under the heading, within 2 text heights, that has a digit and no "@"
- Part: "P.O. Box" plus the nearest number beside or under it, 2 to 7 digits with confidence at least 0.85 (`plain_number`)
- Part: the values beside "Premises No", Region, Street, Area, Building or Floor, plus a wrapped second line (`second_line`)
- Parts are joined with ", ", duplicates removed, then `respace` (lines 258-267) puts back spaces that OCR dropped

### Output and API security (build_output, main.py lines 550-567; require_basic_auth, main.py lines 582-588)
- `finance` has 12 keys: license_no, company_name, license_type, legal_type, license_issue_date, license_expiry_date, license_issuing_authority, issuing_emirate, nature_of_business, address, email, telephone_no
- `gi` has 7 keys: company_id (the licence number), company_name, issue_date, expiry_date, registration_no, email_id, telephone_no
- A field that is not found is null; email and telephone_no are then empty lists
- HTTP Basic Auth is an app-level dependency on every route (line 596); the check uses `secrets.compare_digest` (constant-time compare)
- Wrong login: 401 with a `WWW-Authenticate: Basic` header. Any extraction error: 500 "Extraction failed: ..."
- Username and password are read from the environment variables API_USERNAME and API_PASSWORD; a fallback default exists in the code

### Hub mount (tapp_v2, trade_app_v2.py lines 7-31; hub app, Anoud_fastpai_apps/main.py lines 13-36; MAX_REQUESTS and TIME_WINDOW, core/middleware.py lines 64-65; inside CustomMiddleware.dispatch, core/middleware.py lines 112-159)
- trade_app_v2.py wraps the engine in an APIRouter named `tapp_v2` with GET /health and POST /extract
- It calls `extract()` and `build_output()` from V2 main.py, and reads `REC_MODEL` for /health
- V2's own FastAPI app and Basic Auth are not mounted (comment, lines 5-6)
- /extract takes the PDF plus a `ref_no` query parameter and returns `ref_no` with the same finance and gi output
- The hub main.py mounts one router under the prefix /trade_license_ocr. As the file is now, that router is `tapp_v3`; `tapp_v2` is not imported there
- Hub auth sits in `CustomMiddleware`: Basic Auth with `secrets.compare_digest`, credentials set in .env, 401 on failure
- Hub rate limit: 20 requests per 1 second per client IP, then 429 (`MAX_REQUESTS`, `TIME_WINDOW`, lines 64-65)

### Measurements and limits (README.md lines 72-73, 169-170 and 256-268)
- Measured on 17 sample licences from Dubai, Jebel Ali Free Zone, Abu Dhabi, Ajman, Sharjah and Umm Al Quwain (from README)
- One PDF takes 10 to 31 seconds on a laptop CPU, average 18 seconds (from README)
- About 1 GB of RAM per server process (from README)
- The README gives no accuracy figure, and this folder has no evaluation script
- Only English text is returned; a value printed only in Arabic is not returned (from README, matches `remove_arabic`)
- Dates keep the printed format, which differs per emirate (from README, matches `find_by_keyword`)


## 9. Local small-model OCR

Code: OCR/1-7-2026_gemma (main.py, ocr_extractor.py, prompts.txt, models/Modelfile, workbook.ipynb, indra_poc.py, indra_fields_poc.py) and Experiments/Local qwen2b model (qwen2b_threadpool.py, qwen2b.py)

### Type (extract_data_from_image, ocr_extractor.py lines 256-314)
- FastAPI service for UAE cards: YOLO crops the card, then one call to a local vision language model (VLM, a model that reads an image plus text)
- No training code here: the YOLO weights file (yolo-multipage-OCR-cls.pt, lines 26-27) and the VLM are loaded ready-made
- The VLM is reached through an OpenAI-compatible client. Its default base URL is on the same machine and OPENAI_BASE_URL overrides it (lines 19-22)
- Model active in code: OvisOCR2, a GGUF build from Hugging Face with tag Q8_0 (line 283, Q8_0 = 8-bit quantised weights). The LFM2.5-VL-450M tag is commented out (line 282)
- Input: one card image per request, sent to the endpoint for that card side. Output: JSON with that side's fields
- Also covered below: a notebook of model trials, two scripts that use the indra_ocr package (only one applies position rules), and a separate Qwen2-VL-2B endpoint in the second folder

### API and input check (read_and_validate_image, main.py lines 33-40)
- 5 POST endpoints (lines 42-126): /extract/vehicle/front, /extract/vehicle/back, /extract/resident/front, /extract/resident/back, /extract/license/front
- No document type classifier in this API: the caller picks the endpoint
- An upload is rejected with HTTP 400 unless its content_type starts with "image/"
- Each endpoint passes its own Pydantic schema and system prompt to extract_data_from_image
- GET /health returns status "healthy"
- CORS middleware (browser cross-origin rules) allows all origins, methods and headers (lines 20-26)

### Schemas and prompts (FrontResidentSchema to BackVehicleSchema, ocr_extractor.py lines 30-84)
- 5 Pydantic models: FrontResidentSchema (7 fields), BackResidentSchema (5), FrontLicenseSchema (8), FrontVehicleSchema (8), BackVehicleSchema (7)
- Every field is str or None, default None, with an alias equal to the printed label, for example "Traffic Plate No." or "G.V.W."
- to_strict_schema (lines 112-118): JSON schema by alias, every property required, additionalProperties False, cached with lru_cache
- prompts.txt holds 5 system prompts separated by "---", in the order vehicle front, vehicle back, resident front, resident back, licence front
- Each prompt: a role line, the field list with hints, then numbered rules (extract only what is printed, null if missing, JSON only)
- Hint examples: Model returns only the year; G.V.W. is the value right of that label, not "Empty Weight"; Card Number sits below its label

### YOLO crop (yolo_split, ocr_extractor.py lines 229-253)
- Runs in a worker thread through asyncio.to_thread (line 270)
- _run_yolo_on_frame (lines 203-227): inference with imgsz=320 and conf=0.25, each box cropped with its class name
- No detection: the whole frame is used with class "doc"
- Each crop is JPEG-encoded at quality 85
- Bytes starting with "%PDF" are rendered page by page with PyMuPDF at 150 DPI
- Only the first crop, crops[0], goes on to the model (line 273)

### Image pre-processing (process_image, ocr_extractor.py lines 163-193)
- Called with max_side=1000, quality=95 and skip_yolo=True (line 276)
- If the longest side is over 1000 px, the crop is scaled down with cv2.INTER_LINEAR
- The result is encoded as JPEG quality 95 and wrapped in a base64 data URI
- enhance_contrast (CLAHE, a local contrast equaliser) and deskew are defined (lines 86-110) but not called in this flow
- crop_document_with_yolo (largest box, conf 0.45, 3% padding, lines 120-161) is skipped because skip_yolo is True

### Model call (extract_data_from_image, ocr_extractor.py lines 280-307)
- AsyncOpenAI client with max_retries=0 (line 22)
- System message is the card prompt. User message is "Extract the fields listed above from this document." plus the image
- temperature 0.2
- response_format json_schema: name document_extraction, strict True, schema from to_strict_schema
- extra_body sends cache_prompt True and enable_thinking False

### Validation and response (extract_data_from_image, ocr_extractor.py lines 309-314; main.py lines 57-62)
- The reply is parsed with json.loads, then checked with schema.model_validate
- A parse or validation failure raises ValueError, which the endpoint turns into HTTP 422
- Any other exception becomes HTTP 500 "Internal extraction error"
- Success returns model_dump(by_alias=True), so the JSON keys are the printed labels
- The LLM call time is printed with time.time

### Model trials (workbook.ipynb cells 10, 16-32, 43, 50, 56; models/Modelfile lines 1-2)
- Cell 10: google/gemma-4-E2B-it-qat-mobile-transformers with Hugging Face transformers, visual_token_budget=70, max_new_tokens=512, do_sample=False
- Cells 16-32: LiquidAI LFM2.5-VL-450M GGUF (F16) with llama-cpp-python and Llava15ChatHandler; n_ctx tried at 8192, 4096 and 2048
- Cell 23: image resized to 640 px on the longest side, JPEG 85, temperature 0.1, repeat_penalty 1.15, max_tokens 250
- Cells 43 and 56: OpenAI-client version with CLAHE, deskew, resize and strict json_schema; cell 56 resizes to 1200 px first, then CLAHE and deskew
- Cell 50: BackLicenseSchema with enums for permitted vehicles (8 values) and transmission (2 values)
- Modelfile: two FROM lines, the LFM2.5-VL-450M F16 GGUF and its mmproj GGUF (the vision projector), and no other settings

### OCR plus rules POC, label matching (extract_fields, indra_fields_poc.py lines 228-266)
- Script with no VLM and no regex: indra_ocr (an external OCR package) gives text lines with box and confidence, then rules pick the values (docstring lines 1-26)
- LABELS (lines 51-83): 31 fields, each with the labels printed on UAE and Qatar cards
- match_label (lines 116-137): fuzzy match of the line start or end against a label with difflib SequenceMatcher; MIN_MATCH = 0.75
- value_of (lines 147-164): text fields need 3 or more letters and no digits; number fields need at least 4 digits by default
- Confidence floors: 0.6 for names and places (MIN_TEXT_CONF), 0.8 for numbers, dates and codes (MIN_CODE_CONF)
- Value order: rest of the label line, then the same row to the right, then a line just below or above (candidates, lines 175-195)

### OCR plus rules POC, orientation, MRZ and output (ocr_upright, indra_fields_poc.py lines 273-282)
- OCR runs with indra's orientation model off (turn=False)
- Fewer than 5 good lines (MIN_GOOD_LINES): the 3 other quarter turns are tried and the best one is kept
- A good line has confidence of 0.8 or more and at least 3 letters (good_lines, lines 269-270)
- parse_mrz (lines 198-215): reads the 3 machine-readable lines on the back of the UAE resident card by fixed character positions
- Output (main, lines 291-326): fields.csv with one row per page image, plus one JSON per image with the fields and all OCR lines
- indra_poc.py (main, lines 59-102) only dumps raw indra_ocr results (JSON, markdown, summary.csv) for 5 document groups, with MODE "auto" and MAX_PAGES 4

### Qwen2-VL endpoint, model and route (get_document_type, qwen2b_threadpool.py lines 74-100)
- Separate FastAPI experiment: the model runs inside the API process with Hugging Face transformers, with no model server
- Model "Qwen/Qwen2-VL-2B-Instruct", loaded with torch.float32 and device_map "cpu" (lines 15-21)
- POST /document-type takes a list of image uploads. GET / returns {"status": "Running"}
- The task is document type only, with no field extraction
- The prompt lists 6 UAE types (driving licence, residency permit, vehicle registration, front and back) with keyword lists and asks for {"document_type": "..."}
- Response: {"responses": [...]} with the raw model text per image. The json.loads step is commented out

### Qwen2-VL endpoint, generation and concurrency (extract_fields_sync, qwen2b_threadpool.py lines 23-68)
- The prompt is wrapped with "You are an expert document parser" and "RETURN ONLY JSON. NO explanation."
- model.generate under torch.inference_mode: max_new_tokens=120, do_sample=False, repetition_penalty=1.15, use_cache=True
- Only the newly generated tokens are decoded; the input tokens are sliced off
- After each call the image is closed, the tensors are deleted and gc.collect runs
- Thread-pool version: generate runs in a ThreadPoolExecutor(max_workers=2) through loop.run_in_executor, and the images are gathered with asyncio.gather
- Plain version (qwen2b.py lines 29-87): generate is called directly inside an async function, images are handled one by one, and each result is parsed with json.loads


## 10. KYC validation

Code: KYC/Final KYC 20-03-2026 (main.py, templates/index.html, streamlit.py, pyqt_app.py, HOW_TO_RUN.md)

### Type (main.py imports and setup, lines 1-17)
- A FastAPI web app that runs checks on a document image; one HTML page is the front-end
- Pre-trained models only: RapidOCR with its default models for text, DeepFace with ArcFace (a face recognition model) for faces
- Everything else is rules: substring match, a date regex and a pixel-size check
- Five checks, chosen by a `type` form field: keyword_match, expiration, resolution, face_similarity, region_selection
- Input: one document image, plus a selfie for the face check. Output: a JSON result
- The same checks also exist as a Streamlit app (streamlit.py) and a PyQt5 desktop app (pyqt_app.py)

### Input handling (upload, main.py lines 101-107; process, main.py lines 118-128)
- POST /upload saves the file in `uploads/` under a uuid4 name with the original extension and returns that name
- GET /image/{filename} returns a saved file (lines 222-224)
- POST /process form fields: `type`, `image1`, optional `image2`, `keywords`, `region_x`, `region_y`, `region_w`, `region_h`
- /process reads the image from the form itself; it does not look in `uploads/`
- For the keyword, expiry and resolution checks the image bytes go to a temporary .jpg file, deleted in a `finally` block (lines 179-216)
- Errors come back as JSON `{"error": ...}`; main.py raises no HTTPException

### OCR (extract_text, main.py lines 109-116)
- One `RapidOCR()` object with default models is created at import (line 17)
- `extract_text` accepts a file path or a numpy image array
- It returns a list with the text of each OCR line, or an empty list
- OCR runs at line 185, before the type is checked, so the resolution check also runs OCR

### Keyword match (keyword_match, main.py lines 28-38)
- Keywords arrive as one comma-separated string, split and trimmed (line 189); none gives "No keywords provided"
- A keyword is found when its lower-case form is a substring of any lower-cased OCR line
- Result keys: found, not_found, score (count found), percentage, matched
- `matched` is True when 65% or more of the keywords are found
- The reply adds `all_text`, the first 500 characters of the joined OCR text
- `fuzzy_match` (rapidfuzz `partial_ratio`, threshold 70, lines 19-26) is defined but not called in main.py

### Expiry check (find_expiry, main.py lines 40-54)
- The regex `\b\d{2}[-/]\d{2}[-/]\d{4}\b` finds dates written DD-MM-YYYY or DD/MM/YYYY
- Each match is parsed as day, month, year; a match that is not a real date is skipped
- The latest date found is taken as the expiry date
- Later than today gives "Valid", otherwise "Expired"; no date gives "No expiry date found"

### Resolution check (check_resolution, main.py lines 56-67)
- The image is read with `cv2.imread` and its width and height are taken
- "Low Resolution" when the shorter side is under 480 px or the longer side is under 640 px
- Otherwise "Good Quality"; both messages include width x height

### Face similarity (compare_faces, main.py lines 69-93)
- Needs `image2`; without it the reply is "Second image required" (lines 134-139)
- Both images are written to temporary .jpg files and deleted after the call
- `DeepFace.verify` is called with `model_name="ArcFace"` and `enforce_detection=False` (no error when no face is detected)
- No detector backend, distance metric or threshold is set in the code, so the DeepFace defaults decide the result
- Reply keys: match (DeepFace `verified`), confidence and distance, with defaults False, 0 and 0

### Region OCR (process, main.py lines 142-176)
- Needs `region_w` and `region_h` above 0, otherwise "Invalid region dimensions"
- The image is decoded from bytes with `cv2.imdecode`; a region that goes past the image edge returns "Region out of bounds"
- The crop is saved to `cropped_images/` as cropped_<uuid>.jpg
- OCR runs on the crop array; the reply has text, words (the number of OCR lines), region and cropped_image_path

### Web page (templates/index.html script, lines 76-319)
- A dropdown with the 5 types; the selfie input shows only for face similarity, the keywords box only for keyword match
- Choosing a document uploads it to /upload at once (lines 142-168); the Process button posts the form to /process
- Region mode: the user drags a rectangle on a canvas over the image; no Process click is needed
- Screen coordinates are scaled to real pixels with naturalWidth / offsetWidth before the call (lines 154-155, 238-241)
- A selection must be larger than 10 x 10 screen px; the returned text is copied to the clipboard
- Results are shown as formatted JSON text

### Streamlit and PyQt5 front-ends (streamlit.py lines 19-95 and 261-357; OCRWorker, pyqt_app.py lines 100-162)
- Both import RapidOCR and DeepFace and run the checks in the same process; they do not call the FastAPI endpoints
- Both take keywords one per line and lower-case them
- Their resolution rule differs from main.py: low when height < 640 or width < 480 (streamlit.py line 76, pyqt_app.py line 77)
- Their expiry result for a past date is "Expired on DD/MM/YYYY", with the latest date found
- Streamlit has no drag box: the user uploads an already cropped image for region OCR (lines 200-246)
- PyQt5 runs checks in a `QThread` worker and has a drag box in `ImageViewer` (lines 166-287); region text is copied to the clipboard
- pyqt_app.py line 501 builds the type from the menu text; only keyword_match and face_similarity match the worker's branch names (lines 115-151)

### Security and run notes (main.py lines 11-14 and 101-107; HOW_TO_RUN.md lines 34-61 and 94-98)
- main.py has no authentication, no file type check and no size limit on uploads
- Uploaded files stay in `uploads/` and region crops stay in `cropped_images/`; the code never deletes them
- Start command: `uvicorn main:app` (from HOW_TO_RUN)
- Startup takes about 15 to 20 seconds while TensorFlow and the OCR model load (from HOW_TO_RUN)
- The first face check downloads the ArcFace weights, about 130 MB (from HOW_TO_RUN)

### Earlier versions (KYC/16-03 Face similarity/main.py lines 17-91 and utils.py lines 11-124; KYC/KYC 19-03-2026/main.py lines 37-97 and utils.py lines 10-90)
- 16-03 version: endpoints /extract_text and /submit; checks named fraud_detection, expiration_validation, resolution_check and face_similarity; no region OCR
- 19-03 version: added /upload, /validate and /image plus region OCR; helpers lived in utils.py, and moved into main.py in the final version
- Both earlier keyword checks normalised the text and used rapidfuzz `partial_ratio` with threshold 70 before the 65% rule; the final one uses plain substring match
- Both earlier face checks passed `detector_backend="retinaface"` and `align=True`; the final version passes neither
- Both earlier date regexes made the separators optional; the 16-03 `doc_expiry` had no guard for "no date found"
- 16-03 also has document_anchors.py, a dictionary of anchor phrases per country and document type; utils.py imports it but does not use it


## 11. Trade licence tables

Code: Trade_license/rapid_wired_table_26_10_2026 (poc_tables.py, README.md, requirements.txt)

### Type (poc_tables.py docstring, lines 1-9)
- A proof-of-concept command-line script in one file, poc_tables.py. It is not an API
- It finds the tables on trade licence pages and returns their structure (rows, columns, merged cells) as HTML and JSON
- All models are pre-trained ONNX models run on CPU, with no PaddlePaddle (docstring). Nothing is trained here
- Two paths: ruled tables (tables with drawn lines) and borderless blocks
- Input: a PDF, an image or a folder. Output: per document, PNG crops, HTML tables, cells JSON and a summary.json

### Command line and engines (main, poc_tables.py lines 163-181)
- Options: `--out` (default `outputs` next to the script), `--dpi` 150, `--pages` 2, `--det-score` 0.5, `--rec-model`
- A folder input is expanded to its .pdf, .png, .jpg and .jpeg files, sorted
- Four engines are built once: `RapidOCR`, `TableDetector`, `WiredTableRecognition` and `RapidTable` with `ModelType.SLANETPLUS`
- The OCR recogniser defaults to arabic_PP-OCRv5_rec_mobile.onnx in the sibling folder TradeLicense_14_10_2026, if that file exists (line 31)
- With an empty `--rec-model`, RapidOCR runs with its own bundled recogniser

### Rendering (render_pages, poc_tables.py lines 37-47)
- A PDF is rendered with PyMuPDF `get_pixmap` at the chosen DPI, default 150
- Only the first `--pages` pages are rendered, default 2
- The pixels are converted from RGB to BGR, the channel order OpenCV uses
- A non-PDF input is read with `cv2.imread` as a single page
- The `--dpi` help text says thin table lines need 150 or more (line 167)

### OCR (process_page, poc_tables.py lines 123-128; ocr_inside, poc_tables.py lines 77-83)
- RapidOCR runs once per page on the whole page image
- Each result is a 4-point box, the text and a score
- Each table model gets only the OCR lines inside its own crop (lines 133 and 147); the docstring says OCR runs once per page
- `ocr_inside` keeps the OCR lines whose centre lies inside a crop and shifts them to crop coordinates
- OCR time per page is stored as `ocr_s` in the summary

### Ruled frame detection (ruled_frames, poc_tables.py lines 50-64; runs, poc_tables.py lines 67-69)
- The page goes to grayscale; an inverted adaptive mean threshold (block size 15, constant 10) marks ink pixels
- Morphological opening (removes shapes smaller than a kernel) keeps long lines: horizontal kernel of page width / 20, vertical kernel of page height / 60
- The two line masks are combined, dilated with a 3x3 kernel and grouped by connected components (groups of touching pixels)
- A group is a table frame when it is at least 200 px wide, 60 px high and has 5 or more separate line runs (`MIN_W`, `MIN_H`, line 33)
- Code comment: a plain box or colour band has only 2 + 2 edges, so it fails the 5-line test
- Each frame gets a 4 px margin (`MARGIN`); frames are sorted top to bottom

### Ruled tables to cells (process_page, poc_tables.py lines 131-140)
- Each frame is cropped and passed to `wired_table_rec` together with the OCR lines inside it
- The docstring and requirements.txt describe this model as a UNet that segments the table lines
- The result gives cell boxes, logic points (start and end row and column of each cell) and predicted HTML
- Files are saved as p{page}_ruled{k}; the page overview marks the frame in green as R{k}

### Borderless blocks (process_page, poc_tables.py lines 142-157)
- `rapid_table_det` (a YOLO object detector) finds table blocks on the page, confidence `--det-score`, default 0.5
- Its edge detection and rotation classifier are switched off (`use_edge_det=False`, `use_cls_det=False`); comment: pages are flat and upright
- A block whose centre lies inside a ruled frame is skipped, so a table is not reported twice
- A block with no OCR text inside is skipped
- The crop plus its OCR boxes, texts and scores go to `rapid_table` running SLANet_plus (a table structure model from PaddleOCR)
- Files are saved as p{page}_block{k}; the page overview marks the block in red as B{k}

### Cell text (cell_texts, poc_tables.py lines 94-103)
- Each cell polygon is reduced to a box [x0, y0, x1, y1] (`bbox_of`, lines 86-91)
- An OCR line belongs to a cell when its centre point is inside the cell box (`inside`, lines 72-74)
- Lines in one cell are ordered by 15 px vertical bucket, then by x, and joined with spaces
- Each cell record has row, row_end, col, col_end, box and text

### Output files (save_table, poc_tables.py lines 106-115; main, poc_tables.py lines 183-192)
- Per table: the crop PNG, an HTML file, a `_cells.json` file and a `_cells.png` with the cell boxes drawn
- The HTML file keeps the `<table>` part of the model output, with a small border style, saved as UTF-8
- Per page: `p{n}_tables.png`, an overview with all frames and blocks drawn
- Per document: `summary.json` with file name, DPI and, per page, the OCR box count, OCR seconds and every table
- Each table entry has its box, OCR box count, cell, row and column counts (`grid`, lines 118-120) and model seconds

### Models and versions (requirements.txt lines 4-15; README.md lines 39-40 and 57-64)
- Pinned: rapidocr_onnxruntime 1.4.4, onnxruntime 1.26.0, opencv-python 4.11.0.86, numpy 1.26.4, PyMuPDF 1.28.2
- Table packages: rapid-table-det 1.0.3, wired_table_rec 1.2.0, rapid_table 3.0.2, table_cls 1.2.0
- table_cls is listed in requirements.txt, but poc_tables.py does not import it
- Model files: unet.onnx 8 MB, yolo_obj_det.onnx 102 MB, slanet-plus.onnx 7.4 MB (from README)
- The models download automatically on the first run, about 250 MB in total (from README)

### Findings on the samples (README.md lines 66-79)
- The README heading names 17 sample PDFs, but its results table is an unfilled placeholder, so it gives no result numbers
- Only Abu Dhabi and Ajman licences print ruled tables; the other samples use borderless layouts (from README)
- The YOLO detector missed light-grey ruled tables and merged neighbouring tables, so line morphology is used for ruled frames (from README)
- `wired_table_rec` needs one table per crop; with two tables in a crop it invents filler cells (from README)
- SLANet_plus over-segments borderless key-value areas and is good on real column tables (from README)
- The rotation classifier flipped one table by 180 degrees, so the script turns it off (from README)


## 12. Claims query agents

Code: Experiments/langgraph/medical_projects/Multi_agent (claims_agents.py)

### Type (module docstring, claims_agents.py lines 1-28)
- A POC that answers plain-English questions from MongoDB with 5 small agents in a fixed order: Generator, Validator, Connection, Executor, Answer
- LLM: Qwen on Ollama (qwen2.5-coder:3b by default), pre-trained, called through the OpenAI-compatible endpoint
- Only the Generator and Answer agents call the LLM; Validator, Connection and Executor are plain code and pymongo
- No agent framework is imported: each agent is a Python class with a run() method, ordered by a Crew class
- Input: a question. Output: a short answer plus the query, the match count, the rules used and the step log
- Runs from the command line (check, seed, ask, demo) and as an optional FastAPI app (POST /ask)

### Settings and LLM call (SETTINGS and call_llm, claims_agents.py lines 45-53 and 126-134)
- DB_NAME = claims_demo; model name from the environment variable OLLAMA_MODEL, default qwen2.5-coder:3b
- MAX_RETRIES = 2 (extra tries after the first), RESULT_LIMIT = 100 rows, TIMEOUT_MS = 5000, SHOW_ROWS = 10
- OpenAI client pointed at Ollama (address from an environment variable), timeout 300 seconds
- call_llm sends one system and one user message with temperature 0 (docstring: the same question gives the same answer every time)
- json_mode=True adds response_format {"type": "json_object"}, so the model must reply with JSON

### MongoDB connection (get_uri and get_client, claims_agents.py lines 59-74)
- The connection string is not written in the code: it is read from an environment variable
- read_only=True tries MONGO_URI_RO first (a read-only database user), then falls back to MONGO_URI
- If no variable is set, getpass asks for it at a hidden prompt and keeps it for that run only
- Clients are cached per connection string in _clients; serverSelectionTimeoutMS=8000

### Practice data (SCHEMA and seed_data, claims_agents.py lines 80-120)
- Made-up practice data written by seed_data with random.seed(42) (comment: same fake data every run)
- Three collections in claims_demo: policies (8 rows), claims (40 rows), garages (5 rows)
- policies: policy_no, holder, city, premium, and a nested vehicle with make, model, year
- claims: claim_no, policy_no, garage, amount, status (open, approved, paid, rejected), days_open
- garages: name, city, in_network (true or false)
- seed_data drops and refills only these three collections; it needs a user that can write (docstring)
- The SCHEMA text describes the three collections and is placed inside the generator prompt

### State object (AgentState, claims_agents.py lines 140-150)
- A dataclass: one object passed from agent to agent
- Fields: question, query, connection, rows, total, rules, answer, errors, log
- query holds {"collection": ..., "filter": {...}}; connection holds the database name
- errors collects failure reasons; log collects the step lines that are printed or returned

### Agent 1: query generator (GENERATOR_SYSTEM and QueryGeneratorAgent, claims_agents.py lines 156-180)
- Job: turn the question into a MongoDB find query, a JSON object with the keys "collection" and "filter"; written to state.query
- System prompt: the schema, "use only the fields listed", dot notation for nested fields, and 3 worked examples (few-shot)
- Operators named in the prompt: $gt, $gte, $lt, $lte, $eq, $in
- Calls call_llm with json_mode=True and parses the reply with json.loads
- On a retry, the user message also carries the last error and the words "Fix it."
- On bad JSON or an Ollama error: query = None and a "generator error" is added to errors

### Agent 2: validator guardrail (check_filter, validate_query, ValidatorAgent, claims_agents.py lines 186-253)
- An allow-list in plain code: anything not listed is rejected (section comment)
- validate_query: the query must be a JSON object with exactly the keys collection and filter; the collection must be policies, claims or garages
- check_filter: every field must be in ALLOWED_FIELDS for that collection; values and operator operands must be plain (None, str, int, float, bool); $in and $nin take a list of plain values
- Field operators allowed: $gt, $gte, $lt, $lte, $eq, $ne, $in, $nin. Logic operators: $and, $or, checked recursively, depth above 4 rejected
- An operator outside these lists, or top-level keys that are not exactly collection and filter, gives a reason starting with "unsafe:"
- ValidatorAgent.run returns "ok", "refuse" (reason starts with "unsafe:") or "retry" (any other reason), and adds the reason to errors

### Agent 3: connection (ConnectionAgent, claims_agents.py lines 259-273)
- REGISTRY maps a database name to the collections it serves; here one entry: claims_demo with the three collections
- Looks up the query's collection and writes the database name to state.connection
- Class comment: the agent picks a name and never sees a password; credentials stay in environment variables or a secrets manager
- The log line says whether a read-only user (MONGO_URI_RO) is set
- No match: adds "no database serves collection" to errors and returns False

### Agent 4: executor (ExecutorAgent, claims_agents.py lines 279-290)
- Opens the client with get_client(read_only=True) and uses the database named in state.connection
- count_documents with maxTimeMS=5000 writes state.total (all matches)
- find without _id, limit(100), max_time_ms(5000) writes state.rows (at most 100 rows)
- A PyMongoError adds "execution error" to errors and returns False

### Agent 5: answer with RAG (RULES and AnswerAgent, claims_agents.py lines 296-336)
- RAG here: retrieve the matching business rules first, then let the LLM answer from the rows plus those rules
- 5 business rules in RULES; TfidfVectorizer(stop_words="english") is fitted on them (TF-IDF: word weights, higher for rarer words)
- retrieve(text, k=2): dot product of the rule vectors and the text vector; the top 2 are kept only if their score is above 0
- Retrieval text: the question plus the collection name
- If total is 0, the answer is "No matching records." and the LLM is not called
- LLM input: question, total matches, first 10 rows as JSON, retrieved rules. System prompt: 2-3 short sentences, ONLY the data and rules given, do not invent numbers
- If the LLM call fails, the answer falls back to a plain text table of the rows

### Routing and run loop (Crew.ask, claims_agents.py lines 342-361)
- Crew builds the five agents once; ask() creates a new AgentState for each question
- At most MAX_RETRIES + 1 = 3 tries; each try runs the generator, then the validator
- Verdict "refuse": returns at once with a "Request refused" answer (comment: never retry an unsafe request)
- Verdict "retry": the next try starts, and the generator is shown the validator's reason
- Verdict "ok": Connection, then Executor; if both succeed, the Answer agent runs and the state is returned
- If Connection or Executor fails, the error is stored and the next try starts
- After 3 failed tries the answer is "Sorry, I could not answer after 3 tries" plus the last error

### API and command line (FastAPI app, show, check, main, claims_agents.py lines 367-437)
- Optional FastAPI app "Claims Assistant" (app = None if FastAPI is not installed): POST /ask with a question
- Response keys: answer, total_matches, query, rules_used, steps; one Crew is kept in _crew and reused
- Commands: check, seed, ask "<question>", demo; anything else prints the docstring
- check: asks Ollama for its model list (is the model pulled?) and counts the documents in the three collections
- show prints the log lines, a table of up to 10 rows and the answer
- demo runs the 6 DEMO_QUESTIONS with timing, including a delete request (comment: guardrail test) and a wrong-collection field (comment: retry)


## 13. Claim attachment intake

Code: classification (test.ipynb), classification/CNN (crop_dataset.py, app.py), classification/yolo (best.pt weights only, no code)

### Type (test.ipynb cells 11, 12, 14, 15, 16 and 21)
- A notebook prototype run cell by cell, not an API
- Three models in a chain: a YOLO detector with custom weights, TinyCLIP zero-shot, and the DINOv2 classifier of project 4
- Nothing is trained in these cells: all three models are loaded ready-made
- Input: one folder of claim files. The code handles images, PDFs and emails (.eml, .msg)
- Output: cropped JPEGs sorted into cars/ and doc/, plus a printed document type and confidence per doc crop
- Cell numbers here count from 0, in notebook order

### Input handling (file listing, test.ipynb cell 12; loop, test.ipynb cell 14)
- files = every path under one claim folder, found recursively with Path.rglob
- The folder path is hard-coded in cell 12
- Cell 14 reads each file as bytes and calls detect_document_crops
- A file that raises an error is printed as skipped and the loop goes on
- The email route (process_file, cell 21) is run in cell 24 on the first file only; the cell 14 loop does not call it

### File type detection (sniff, test.ipynb cell 21)
- Type is decided from the first bytes of the content, never from the extension (docstring: .tmp and .jfif names lie)
- Content starting with %PDF: pdf
- JPEG or PNG signature (the fixed bytes at the start of such files): image
- Outlook container signature: msg
- A mail header such as From:, Date:, Received: or Subject: at the start (checked in the first 2048 bytes): eml
- Anything else returns None, and process_file prints a skip message

### Email unpacking (extract_attachments, test.ipynb cell 21; process_file, test.ipynb cell 21)
- .eml: Python email library; keeps each non-multipart part that has a file name or is an image
- .msg: extract_msg library; keeps attachments whose data is raw bytes, so embedded messages are skipped
- Attachments under 20,000 bytes are dropped (MIN_ATTACHMENT_BYTES; the comment says signature and logo images)
- Duplicate attachments are dropped by md5 of their bytes
- process_file sends PDFs and images to detect_document_crops and calls itself on each email attachment
- MAX_EMAIL_DEPTH = 2: an email found at that depth is skipped with a printed message

### Pre-processing (detect_document_crops, test.ipynb cell 12; to_jpeg_bytes, test.ipynb cell 12)
- PDF test: the first 4 bytes are %PDF
- PDF pages are rendered with PyMuPDF at 150 DPI in RGB, then converted to a BGR array for OpenCV
- Each PDF page keeps its page number, starting at 1
- Images: opened with PIL, EXIF rotation applied, converted to RGB, re-saved as JPEG quality 95
- The JPEG bytes are then decoded with OpenCV (cv2.imdecode)
- An unreadable file raises a ValueError saying it is not a readable image or PDF

### Document detection and cropping (_run_yolo_on_image, test.ipynb cell 12)
- Ultralytics YOLO with the custom weights yolo/best.pt, confidence threshold 0.25
- Every detected box is cut out of the image and encoded as JPEG quality 95
- Each crop is a dict: class (the YOLO class name), file_bytes, and page for PDFs
- No box found: the whole image is returned as one crop with class "doc"
- The weights are loaded inside the function, so on every call
- The yolo folder holds only best.pt: no training code and no class list. The code names one class, "doc"

### Saving crops (process_doc, test.ipynb cell 14)
- Output folder: crops/
- File name: original stem, original extension, page number for PDFs, crop counter, YOLO class, then .jpg
- Bytes are written as they are, because they are already JPEG
- results = the list of saved crop paths, used by the next cell

### Car or document filter (model load, test.ipynb cell 11; car_detect, test.ipynb cell 12; sorting loop, test.ipynb cell 15)
- Model: wkcn/TinyCLIP-ViT-61M-32-Text-29M-LAION400M, loaded with AutoModelForZeroShotImageClassification
- Zero-shot: the classes are given as text prompts, so no training is needed
- Two prompts: one for a whole car or a close-up of a damaged car part, one for an ID card or a document
- Softmax over the image-to-prompt scores; the higher one gives the label Car or Document
- car_detect applies no confidence threshold: the top label is always used
- Cell 15 copies each crop to cars/ when the label is Car, otherwise to doc/

### Document type classification (classify loop, test.ipynb cell 16; classify_pil, CNN/app.py lines 19-28)
- Imports classify_pil from CNN.app and calls it in-process, not over HTTP
- Runs on every file in doc/ and prints file name, prediction and confidence
- classify_pil: DINOv2 embedding, then Logistic Regression probabilities (see project 4)
- Confidence below 0.8 gives UNKNOWN (REJECT_THRESHOLD, CNN/app.py line 10)
- 6 classes: driving, resident and vehicle, each front and back (EXPECTED_DIRS, CNN/train_v2.py line 43)

### Training data cropped the same way (main, CNN/crop_dataset.py lines 28-78)
- Aim in the docstring: make the classifier's training set look like the YOLO crops it will see
- Same weights (yolo/best.pt) and confidence 0.25; only boxes of class "doc" are used
- Takes the largest doc box and crops only if it covers less than 80% of the frame (--max-frac)
- The crop gets 2% padding (--pad) and is saved as <name>_crop.jpg at JPEG quality 95
- The original is moved to CNN/dataset_uncropped/<class>/; nothing is deleted
- A CSV log (cropped.csv) records class, original, crop, box, confidence and frame fraction; --dry-run only prints

### Earlier experiments kept in the notebook (experiments, test.ipynb cells 29-68)
- Cell 29: a 4-prompt TinyCLIP test that prints "Check again" when the top probability is 0.5 or lower
- Cells 30-38 and 49-58: first DINOv2 tests with a 75/25 stratified split and LogisticRegression (max_iter 2000)
- Same cells: a kNN vote, the mean of the top 3 cosine similarities per class
- Cells 61-63: pHash (perceptual hash) baseline, one master image per class, smallest hash distance wins
- Cells 64-68: cosine similarity of DINOv2 CLS embeddings against one master image
- Cells 45-46: dataset preparation, PDF pages saved as PNG and images copied under new names

### API launch and test cells (API cells, test.ipynb cells 69-71)
- Cell 69 trains with the older CNN.train.train function (test_size 0.25) and saves classy_2.joblib
- Cell 70 starts the FastAPI app from CNN.app with uvicorn in a background thread on port 8000
- The last two lines of cell 70 set server.should_exit and join the thread, which stops the server
- Cell 71 posts the first 2 files of a test folder to /classify with requests and prints the JSON


## 14. Trade licence VL-only extractor

Code: Trade_license/llm approaches/Trade_license_08_09_2026 (vl_extractor.py)

### Type (module docstring, vl_extractor.py lines 1-26)
- A script and importable module, not an API: a CLI plus extract, extract_with_meta and extract_batch
- One pre-trained vision language model (VLM, a model that reads an image plus text) behind an OpenAI-compatible server; llama.cpp by default, Ollama as an option
- No text layer, no OCR engine and no regex for extraction: the model reads the page image
- PyMuPDF is used only to render the page (get_pixmap). The re module is used only when merging answers
- Input: a UAE trade licence PDF, or a folder of PDFs. Output: a TradeLicenseData object with 11 fields, printed as JSON or saved as CSV

### Config (module constants, vl_extractor.py lines 53-70)
- Server URL, model, backend, timeout, DPI, strip count, image format and the transcribe switch are read from VL_ environment variables with defaults
- VL_MODEL is empty by default: the model ID is then the first one the server lists (get_client, lines 230-236)
- Render defaults: 200 DPI, longest side capped at 2048 px, JPEG quality 90
- Strip defaults: 3 strips (VL_TILES) with overlap 0.06 (VL_TILE_OVERLAP)
- Token cap VL_MAX_TOKENS: 1500 with the transcribe step on, 800 with it off. Request timeout 300 seconds
- With backend "llamacpp" each request also sends cache_prompt True and enable_thinking False

### Output schema (TradeLicenseData, vl_extractor.py lines 77-115)
- Pydantic model with 11 fields: license_no, company_name, license_type, issue_date, expiry_date, issuing_authority, issuing_emirate, nature_of_business, registration_No, email_Id, contact_No
- All fields are optional with default None
- nature_of_business and contact_No are lists of strings
- issuing_emirate is a Literal of the 7 emirate names
- Each field description names the printed labels to look for and the rows to avoid; these descriptions are reused in the prompt

### Transcribe-first response model (_response_model, vl_extractor.py lines 118-133)
- With VL_TRANSCRIBE on (the default), a rows field is put first in the reply schema
- rows is a list of 'Label: value' strings: at most 40 items, each at most 150 characters
- The model lists the rows it can read before it fills the fields
- Reason in the docstring: a small model otherwise answers the first field before it has looked at the page
- Built with pydantic create_model as "TradeLicenseReading". rows is logged, not returned

### Rendering and strips (render_page and page_tiles, vl_extractor.py lines 139-177)
- render_page: PyMuPDF get_pixmap at the chosen DPI without alpha, converted to an RGB PIL image, then shrunk to 2048 px if larger (LANCZOS)
- Default is the first page only: pages=(0,)
- page_tiles cuts the page into n full-width horizontal strips; each strip extends 6% of a strip height into its neighbours
- n of 1 or less returns no strips, so only the full page is sent
- image_to_data_uri: JPEG quality 90 (or PNG) as a base64 data URI
- Reason in the docstring (lines 11-17): the server gives every image about 256 tokens whatever its pixel size, so a strip shows the model more detail

### Prompt (build_system_prompt and build_user_text, vl_extractor.py lines 183-224)
- System prompt: a role paragraph, the field list generated from the schema descriptions, then 7 numbered rules
- Rules include: find the label first, then read the value on the same row; return the English value and never translate; copy dates as printed; null if not legible
- Rule 4: license_no and registration_No come from different rows, and numbers from other registers are not requested fields
- Full-page user text: "Extract the fields listed above from this trade licence page."
- Strip user text says which strip it is (top, middle or bottom part) and to return null for fields not visible in it
- The system prompt is the same for every request; the code comment says this keeps llama.cpp cache_prompt hitting on the shared prefix

### Model call (_call_vl, vl_extractor.py lines 239-286)
- client.chat.completions.parse with response_format set to the Pydantic model, so the reply must follow its JSON schema
- temperature 0 and max_tokens 1500 by default
- Exactly one image per request; the docstring says requests with two or more images crashed the llama.cpp server
- OpenAI client: timeout 300 seconds and max_retries 0 (get_client, lines 230-236)
- If max_tokens is hit while transcribing (LengthFinishReasonError), one retry runs with fields only and max_tokens 800
- If the limit is hit again, all fields are returned as null. Prompt tokens, completion tokens and elapsed seconds are logged

### Merging page and strips (_merge_views, vl_extractor.py lines 321-346)
- The full-page answer decides which value belongs to which label; the strips are used to sharpen the characters
- license_no, registration_No and email_Id: the closest strip value replaces the page value only at similarity 0.5 or more; a strip fills the field if the page gave null
- contact_No: each page number is swapped for its closest strip reading at similarity 0.6 or more
- Every other single-value field: the page value wins and a strip only fills a null
- nature_of_business: union of page and strip items, near-duplicates dropped at similarity 0.85 (_dedupe), Arabic-script items dropped (_latin)
- Similarity is the difflib SequenceMatcher ratio on normalised text: NFKC, casefold, whitespace and these characters removed: hyphen, en dash, underscore, full stop, comma, colon, semicolon, round and square brackets, quotes, plus, slash, backslash (_canon and _similar, lines 292-298)

### Multi-page merge and public functions (_merge_pages and extract_with_meta, vl_extractor.py lines 349-398)
- Per page: 1 full-page request plus 1 request per strip, so 4 requests with the default 3 strips
- With several pages, the first non-null value wins for single-value fields
- List fields become a de-duplicated union with Arabic-script items dropped
- Meta returned with the data: model, pages, dpi, tiles, image size in px, request count, total prompt and completion tokens, total elapsed seconds
- extract returns only the data object

### Batch and CLI (extract_batch and _cli, vl_extractor.py lines 401-457)
- extract_batch runs every *.pdf under a folder (recursive) and makes one row per file
- A failure on one file is caught and written to an error column, and the batch continues
- List fields are joined with " | " for the CSV
- CLI arguments: target, --out, --dpi, --pages, --tiles, -q
- Folder target: writes a CSV (default eval/vl_results.csv, utf-8-sig) and prints the table. File target: prints JSON with a _meta block
- No scoring against ground truth in this file


## 15. Query OCR API

Code: OCR/4-8-Query_OCR (main.py, config.py, services/ocr_service.py, services/translation_service.py, services/azure_client.py, routers/custom_query.py, routers/driving_license.py, models/schemas.py, tests/test_api.py)

### Type (app, main.py lines 36-44)
- A FastAPI service that extracts named fields from document images and PDFs
- No model is trained here: it calls the Azure Document Intelligence prebuilt-layout model with the query fields feature
- Query fields: the caller names the fields it wants and the service returns a value for each
- Azure Translator adds Arabic copies of some English values
- Covers driving license, resident ID, vehicle registration card and trade license, plus a free-form query endpoint
- Input: one uploaded file (and a field list on the query endpoint). Output: JSON with message, messageType and response

### Routing (API_PREFIX and include_router, main.py lines 55-61)
- Five routers are mounted under the prefix /api/v1
- Eight POST routes under /api/v1/extract: driving-license front and back, resident-id front and back, vehicle front and back, trade-license, query
- GET / and GET /health return service name, version and status (lines 64-82)
- All route functions are async def

### Upload validation (_validate_file, routers/driving_license.py lines 14-28)
- The same helper is imported by the other four routers
- A missing file name returns 400
- The extension must be .jpg, .jpeg, .png, .pdf, .tiff or .bmp. Anything else returns 415
- The check uses the file name only, not the file content
- After reading, a zero-byte upload returns 400 "Uploaded file is empty." (for example lines 40-42)

### Query field presets (DF_FIELDS to TR_FIELDS, services/ocr_service.py lines 26-91)
- Seven fixed lists of field names, one per document side
- Driving license front has 8 fields, back has 1 (Traffic_code_no)
- Resident ID front has 7 fields, back has 5
- Vehicle card front has 9 fields, back has 8
- Trade license has 8 fields: licence number, company name, issue and expiry dates, register number, email, phone, mobile
- The same lists appear in workbook.ipynb, the exploration notebook in the folder

### Azure query call (execute_azure_query_analysis, services/ocr_service.py lines 112-134)
- Calls begin_analyze_document with model_id "prebuilt-layout", the file bytes, features=[QUERY_FIELDS] and the field list
- poller.result() blocks until Azure finishes
- The output dict starts with every requested field set to None
- Values are filled from the first document's fields only
- _extract_field_value (lines 94-109) takes value_string, then content, then value from an SDK field object; from a dict it takes valueString, then value_string, then content
- The code adds no retry, timeout or image pre-processing of its own

### Field mapping (map_driving_license_front to map_trade_license, services/ocr_service.py lines 141-254)
- Seven mapper functions turn the raw dict into one Pydantic model per document side
- Arabic copies through to_arabic: name, nationality, place of issue, occupation, employer, owner, company name
- Vehicle back and driving license back have no translated fields
- Driving license back: permitted_vehicle is fixed to "Light Vehicle" with a fixed Arabic value
- transmission_type is read from the result, but it is not in the DB_FIELDS query list

### Translation (translate, services/translation_service.py lines 14-40)
- Azure Translator client, English to Arabic by default
- Wrapped in lru_cache(maxsize=1024) (keeps recent results in memory, so repeated text is not sent again)
- Blank text returns None
- If the Translator settings are missing, the client is None and translate returns None
- A failed call is logged as a warning and returns None, so the request still succeeds

### Custom query endpoint (extract_custom_query, routers/custom_query.py lines 28-76)
- POST /api/v1/extract/query takes a file and a form field named query_fields
- query_fields can be a JSON array string or a comma-separated string
- An empty field list returns 400
- No fixed schema and no translation on this route
- Response has extracted_fields, query_count and matched_count (number of non-empty values)

### Response and errors (BaseResponse, models/schemas.py lines 11-15)
- BaseResponse[T] is a generic Pydantic wrapper: message, messageType ("S" for success) and response
- Every extraction route sets response_model to BaseResponse of its data model
- Extracted text fields are Optional strings with default None
- Routes re-raise HTTPException unchanged. Any other exception is logged and returned as 500 with the error text in detail
- Status codes set in the code: 400, 415 and 500

### Config and security (Settings, config.py lines 10-39)
- pydantic-settings reads .env. Unknown keys are ignored (extra="ignore")
- Settings hold the Azure endpoints and keys, app title, version, host, port (default 8000) and a DEBUG flag
- Azure clients are created on first use and then reused (services/azure_client.py lines 19-44)
- CORS middleware allows all origins, methods and headers (main.py lines 47-53)
- No authentication dependency is defined on any route in this code

### Tests (test functions, tests/test_api.py lines 15-249)
- 13 pytest functions using FastAPI TestClient
- The Azure Document Intelligence call is replaced with unittest.mock.patch in all 8 extraction tests
- translate is also patched in 4 of them
- Checks the root and health endpoints, and that all 10 routes are in the OpenAPI schema
- Checks 415 for an unsupported extension and 400 for an empty file
- Custom query test: 3 fields asked, one comes back None, expects query_count 3 and matched_count 2


## 16. Voice form

Code: SpeechToText (app.py, chat_interaction.py)

### Type (app.py lines 1-36)
- Single-file Streamlit app that fills a vehicle-details form from a voice recording
- One call to a pre-trained multimodal LLM (Gemini, through the google-genai SDK): the audio itself is sent to the model
- No separate speech-to-text step and no model trained in this project
- Input: a microphone recording. Output: a field and value table, downloadable as JSON

### Setup (app.py lines 5-9)
- Page title "Voice Extractor", centred layout (st.set_page_config)
- Gemini API key is set in .env and loaded with python-dotenv
- One genai.Client is created at the top of the script
- The list named fields holds the 13 form fields, for example Select Make, Select Model Year, Chassis No, Plate Number, Engine Type

### Session state (app.py lines 11-12)
- st.session_state.results: dict of field name to value, all empty strings at the start
- st.session_state.last_audio: bytes of the last processed recording, None at the start
- Session state keeps these values across Streamlit reruns (Streamlit runs the whole script again on every interaction)

### Editable table (app.py lines 15-17)
- The results are shown with st.data_editor as two columns: Field and Value
- The Field column is disabled (read-only); the Value column can be typed over
- The edited table is written back to session state on every run, so manual corrections are kept

### Audio capture (app.py lines 18-22)
- st.audio_input ("Record your details") records from the browser microphone
- The recording is read into memory as bytes; no file is written to disk
- New bytes are compared with last_audio; the model is called only when they differ, which stops repeat calls on reruns
- app.py does not import streamlit-mic-recorder, although requirements.txt lists it

### LLM call (app.py lines 23-29)
- Model: gemini-3.1-flash-lite-preview, called with client.models.generate_content
- Contents: one text instruction plus the audio as inline bytes (types.Part.from_bytes, MIME type audio/wav)
- The instruction is one line: extract the listed fields as JSON, use an empty string when a field is not found
- response_mime_type is application/json, so the model must answer in JSON
- No response schema and no temperature are set
- A spinner "Extracting info..." shows while the call runs

### Output parsing and merge (app.py lines 30-35)
- response.text is parsed with json.loads
- Only non-empty values overwrite stored results, so earlier values stay when a new recording does not mention a field
- Returned keys are not checked against the field list
- The merge loop sits in a try/except that ignores errors; json.loads itself is outside that try block
- st.rerun() redraws the table with the new values

### Download (app.py line 36)
- Button "Submit & Download JSON" downloads the session results as result.json (json.dumps, indent 2)
- The download is the only save step in the script; nothing is written to a database or to a file on the server

### Conversational variant: state and chat screen (chat_interaction.py lines 8-41)
- Three fields: Name, Nationality, Place_of_Issue
- Session state: memory (collected fields), chat_history, last_audio, status (idle, processing, done), completed
- A greeting from the assistant is added when the chat history is empty
- History is drawn with st.chat_message; a banner shows processing, completed or a "speak" hint
- Same st.audio_input recording and same new-bytes check as app.py

### Conversational variant: prompt and reply (chat_interaction.py lines 42-100)
- Model: gemini-2.0-flash-lite; audio sent as inline audio/wav bytes; JSON response type
- Prompt role: friendly onboarding assistant that extracts the fields, asks only for missing ones, keeps replies short and confirms when all are collected
- Required JSON: reply (text), fields (the three values), completed (true or false)
- The current memory is pasted into the prompt as JSON on every turn; earlier recordings and chat history are not sent again
- Non-empty fields update memory; a "Voice Input" user line and the model reply (text only, no speech output) are added to the chat history
- json.loads and the merge sit in one try block; any exception sets status back to idle and calls st.error with the error and the raw text
- st.rerun() runs right after the call, also in the error case (line 96)
- Memory is shown with st.json and downloads as result.json (json.dumps, indent 4)


## 17. Police report APIs

Code: OCR/Try-vision ocr/police_report_apis (main.py, police_report_controller.py, ocr_engine.py, coordinates_sort.py, pdf_tables.py, sharjah_police_report_img.py, abu_dhabi_police_report.py, dubai_police_report.py, doha_police_report.py)

### Type (app and endpoints, main.py lines 27-111)
- A FastAPI service with one POST endpoint per police report format
- Paths: /police_report/rafid (Sharjah), /police_report/saaed (Abu Dhabi), /police_report/dubai, /police_dept (Doha)
- Field extraction is rule-based: regex and keyword rules per report layout
- No model is trained here: OCR is the pre-trained Vision service and translation uses the deep_translator library
- Google Cloud Vision OCR reads page images for Sharjah and for the claim text in Doha
- PyMuPDF reads the text layer and tables for Abu Dhabi, Dubai and Doha
- Input: one PDF upload. Output: JSON with message, messageType and response

### Endpoints and upload handling (handle_police_report, police_report_controller.py lines 54-131)
- Each endpoint passes its upload list and its parser function to handle_police_report (main.py lines 94-111)
- A request with more than one file gets an error message back
- The upload is saved to the images folder with a random 0 to 999 prefix on the file name
- File type is detected from content: the filetype library first, then magic-byte checks for PDF, BMP, JPEG, PNG, GIF and HEIC (lines 18-47)
- Only application/pdf goes on. Other types return "Unsupported file type"
- The parser runs through loop.run_in_executor (a worker thread). The saved file is deleted in a finally block

### OCR engine (ocr_process, ocr_engine.py lines 23-73)
- Google Cloud Vision ImageAnnotatorClient, authenticated with a service-account key file whose path is set in .env
- A new client is created on every call
- Input is image bytes or a file path. The call is document_text_detection (the dense-text OCR mode)
- Returns two things: a list of text pieces and the annotations (each word with its bounding box)
- Text pieces: the full text with newlines turned into commas, then split on commas
- On any error it prints the error and returns two empty lists

### Position-based lookup (coordinates_mid_sort, coordinates_sort.py lines 139-190)
- Finds the first OCR word that contains a keyword and takes the centre of its bounding box
- Collects every word whose box crosses that centre line: a row for a wide keyword box, a column for a tall one
- Tolerance target_threshold defaults to 10. The Sharjah parser passes values from 20 to 90 for some labels
- neighbour_sort (lines 193-194) orders the collected words by x for rows or by y for columns
- coordinate_sequence_data (lines 209-239) groups words into lines when y centres differ by less than 10, then sorts each line by x

### Sharjah reports (process_sharjah_police_report, sharjah_police_report_img.py lines 727-797)
- The PDF is turned into PNG page images with Wand (ImageMagick binding) at resolution 300 on a white background
- Pages go to Vision OCR in parallel with ThreadPoolExecutor(max_workers=5)
- process_data (lines 668-715) splits the full text on one of two marker phrases, whichever gives more parts. Page 1 gives accident info, each later page gives one vehicle party
- Two layout branches: text containing "ACCIDENT INFORMATION", and a second layout (process_accident_information, lines 213-324)
- A value is cut from the text between two labels by get_specific_data, on a row found by get_matched_data
- Regex examples: report number is 15 or more digits. find_chassis_no (lines 19-24) starts with a 17-character VIN pattern

### Abu Dhabi reports (police_report_details_abu_dhabi, abu_dhabi_police_report.py lines 391-539)
- No OCR in this file: it reads the PDF text layer and tables with PyMuPDF (fitz)
- table_extract (pdf_tables.py lines 257-296) finds the FAULTY PARTY, NON FAULTY PARTY and PROPERTY DAMAGES sections
- process_party_table (lines 9-36) reads value and label pairs from columns 0-1 and 2-3 into one dict per party
- split_values (lines 101-134) separates cells that hold two fields joined by a comma or slash
- Incident number: a run of 13 or more digits near the "Accident Report" heading (get_accident_rep_num, lines 358-388)
- Driver name, owner name and the accident description are translated to English. Insurer name is translated English to Arabic

### Dubai reports (process_police_report_uae, dubai_police_report.py lines 287-354)
- No OCR in this file: text spans and tables come from PyMuPDF
- Page text is read with ThreadPoolExecutor(max_workers=6)
- Report number: first run of 8 or more digits before the Arabic accident-data heading. Security code: a 5 to 6 digit run
- extract_table_data_uae (pdf_tables.py lines 111-187) finds the row naming both "Affected Party" and "Liable Party"
- extract_incident_data_uae (pdf_tables.py lines 213-247) reads rows from "No. of Vehicles Involved" and stops two rows above the "Driver Name" row
- getVehiclePartyDetails (lines 130-265) builds driver, insurance and vehicle details. make-model-color-year is split on dashes

### Doha reports, text rules (police_report_details_doha, doha_police_report.py lines 680-752)
- Text spans per page come from PyMuPDF get_text("json", sort=True)
- Compiled patterns (lines 18-22): dates as YYYY/MM/DD or YYYY-MM-DD, time as HH:MM, incident number, chassis number
- Most fields are the text found between two Arabic labels (for example get_accident_location, lines 296-329)
- get_vehicle_detail (lines 331-577) cuts the text into one block per vehicle at each chassis-number match
- is_blamed_party is True when the vehicle's plate number appears in the text before its block
- Injured-people and property-damage tables are found by Arabic header labels. An unmatched injury type becomes "major"

### Doha reports, claim text and flags (get_claim_description, doha_police_report.py lines 179-218)
- Claim text first tries OCR: pages rendered with Wand at resolution 300 and read by Vision (get_claim_description_ocr, lines 93-129)
- The text between the Arabic accident-description heading and an end label (such as property damages or injured people) is kept
- If OCR finds nothing, the same section is taken from the text-layer lines
- is_unknown_damage needs an Arabic label match. With a claim translation it also needs a damage word and one of 11 "unknown" phrases
- get_legal_claim (lines 579-593): True when the Arabic word for court appears before the report-status label
- get_guilty_charge (lines 71-91): returns "Courted" when one of a fixed list of Arabic offence phrases is found

### Arabic display and translation (arabic_text_display and english_translate, pdf_tables.py lines 13-39)
- arabic_text_display applies arabic_reshaper.reshape and then bidi get_display to PDF text (display-order Arabic)
- english_translate uses GoogleTranslator from the deep_translator library, Arabic to English by default
- Source and target can be swapped: Abu Dhabi insurer names go English to Arabic
- If translation fails, the input text is returned unchanged
- The Sharjah file has its own english_translate (sharjah_police_report_img.py lines 34-50) that translates only text with 2 or more letters in a row

### Response and validity check (police_report_details_abu_dhabi, abu_dhabi_police_report.py lines 525-535)
- Every parser returns message "success", messageType "S" and response, or a fixed error message with messageType "E"
- Sharjah, Abu Dhabi and Dubai: valid only if more than 3 top-level response values are non-empty
- Doha: valid if at least one response value is non-empty (doha_police_report.py line 739)
- Exceptions inside the parsers are caught, printed with a traceback and turned into the same error message
- Top-level keys shared by all four: vehicle_party, injured_party, property_damage_party, claim_description
- Each vehicle_party item holds driver_detail, insurance_detail and vehicle_detail

### Security and config (check_auth_optional, main.py lines 56-77)
- HTTPBasic is created with auto_error=False, so a request with no credentials is let through (code comment: for Swagger)
- If credentials are sent, they must match the username and password set in .env, else 401
- The comparison uses secrets.compare_digest
- A middleware (lines 34-49) adds three Access-Control-Allow headers (any origin) and calls gc.collect() after each request
- uvicorn runs main:app with one worker. The port comes from the env var named port, default 5055
- The Vision key file path is also read from .env (ocr_engine.py line 32)


## 18. Fleet Excel codes

Code: PNC/30_11_2026/motor_fleet_8_12_2026 (core.py, api.py, app.py, README.md)

### Type (core.py line 1; README.md lines 3-4)
- Rules only: fuzzy string matching with the rapidfuzz library. No machine-learning model and no LLM
- Checks the values typed in a fleet Excel against master tables of names and codes (motor_fleet.json)
- core.py holds the shared logic (load_master and process_workbook), used by a FastAPI service (api.py) and a Streamlit demo (app.py)
- Input: one .xlsx file. Output: the corrected .xlsx and a list of changes

### Master tables (load_master, core.py lines 11 and 37-40)
- motor_fleet.json holds one table per field; each table maps a name to its code
- The first entry of every table is its header row and is dropped on load
- The path is relative, so commands must be run from the project folder (README.md line 39)
- 17 master tables (README.md line 50, the /health example)

### Column map (COLUMNS, core.py lines 19-34)
- 14 master tables are mapped to Excel column headers
- Covered: Transmission Type, Make, Model, Body, Usage, Engine Type, Tonnage, Geographical Area, Import Country, Reg Location, Plate Code, Plate Type, Colour, NCD Years
- Names are identical except one: master table Colour is matched to Excel column Color
- Master tables Reg Place, Cylinders and CC are not used by any column (README.md line 66)

### Reading the workbook (process_workbook, core.py lines 53-62)
- Excel bytes are opened in memory with openpyxl (BytesIO), no temporary file
- Uses the sheet named Vehicle Details if it exists, otherwise the active sheet
- Row 1 is the header row; a dict maps each header text to its column number
- A column is skipped when its header is not in the sheet or its master table is missing
- Header text must match exactly (README.md line 59)

### Fuzzy matching (process_workbook, core.py lines 63-73)
- Loop: column by column, then every row from row 2 to the last row
- Empty cells are skipped
- rapidfuzz process.extractOne returns the single closest master name and its score (0 to 100)
- Scorer fuzz.token_sort_ratio: words are sorted before comparing, so word order does not matter
- Processor utils.default_process: lower-case, each non-alphanumeric character replaced by a space, outer spaces trimmed
- Each column is matched on its own; Make and Model are not cross-checked (README.md line 67)

### Cut-offs (process_workbook, core.py lines 13 and 74-85)
- MIN_SCORE = 80 is the default; the API and the UI can pass another value
- Score 100: treated as exact, the cell is left untouched and nothing is recorded
- Score from the minimum to below 100: status AI-changed, the cell value is replaced by the master name
- Score below the minimum: status Review required, the value stays as typed
- Both statuses add a record: Row, Column, Original, Recommend, Code, Score (1 decimal), Status

### Writing back: comments and colours (add_note and fill_row, core.py lines 15-16, 43-50 and 87-93)
- Each changed or flagged cell gets an Excel comment (author "AI") with status, Code, Original, Recommend and Score
- An AI-changed cell holds the master name, not the code; the master code appears only in the comment and in the change list
- Whole-row fill: green (90EE90) when the row only has AI-changed cells, red (FF7F7F) when any cell needs review
- Colours are applied after all columns are done, so a red row never turns green (code comment, line 87)
- Rows without changes get no fill
- The workbook is saved to memory and returned as bytes together with the change list

### API (api.py lines 13-49)
- FastAPI app; master tables are loaded once when the module is imported (line 14)
- GET /health returns the status and the number of master tables
- POST /process: .xlsx upload plus optional min_score (a query parameter); returns the corrected file, named as the original name without its extension plus _ai_output.xlsx
- /process response headers X-AI-Changed and X-Review-Required carry the two counts
- POST /preview: same input; returns a JSON summary and the list of changes, no file
- A file name not ending in .xlsx, or any processing error, returns HTTP 400

### Streamlit UI (app.py lines 1-38)
- File uploader limited to .xlsx, and a slider "Minimum match score to auto-correct" (50 to 100, default MIN_SCORE)
- Calls the same process_workbook function directly, not the API
- Three counters: cells with changes, AI-changed, Review required
- Change table coloured per row: green for AI-changed, red for Review required
- Download button returns the corrected Excel, named as the original name without its extension plus _ai_output.xlsx
- Master tables are cached with st.cache_data


## 19. Vehicle-or-not classifier and medical image practice

Code: Experiments/langgraph/medical_projects/CNN (vehicle_classifier.py, project2_medical_image_cnn.py)

### Type: vehicle classifier (module docstring, vehicle_classifier.py lines 1-17)
- Practice script. A binary image classifier: vehicle or not vehicle; supervised, one label per image
- Transfer learning (reuse a pre-trained network, train only a new last layer): MobileNetV2 is frozen, one new Dense layer is trained
- Data: the public dataset CIFAR-10, read from the archive already downloaded to the Keras datasets folder; the script does not download it
- TensorFlow / Keras; a command-line script with two commands (train, predict); no API
- Input: one photo. Output: "vehicle" or "not vehicle" plus the probability of vehicle

### Vehicle data and labels (load_data, vehicle_classifier.py lines 50-70)
- Reads the 5 CIFAR-10 training batches straight from the .tar.gz with tarfile and pickle; exits if the archive is missing
- Each row of 3072 numbers is reshaped into a 32 x 32 x 3 photo
- Label 1 = vehicle for airplane, automobile, ship, truck (VEHICLE_CLASSES = [0, 1, 8, 9])
- Label 0 = not vehicle for the 6 animal classes: bird, cat, deer, dog, frog, horse
- A random sample of SAMPLE_SIZE = 5000 photos, without replacement, SEED = 42 (comment: keeps CPU training quick)

### Vehicle split (load_data, vehicle_classifier.py lines 72-75)
- 70% train, 15% validation, 15% test
- Two train_test_split calls: test_size 0.30 first, then that 30% is split in half
- Both are stratified on the label (same vehicle share in every part), random_state 42
- 5000 photos give 3500 / 750 / 750

### Vehicle preprocessing and augmentation (build_model, vehicle_classifier.py lines 89-99)
- No manual features (docstring); preprocessing is done by layers inside the model
- Augmentation (random changes to the training images): RandomFlip horizontal, RandomRotation(0.05), RandomZoom(0.1)
- Augmentation is active only while training, off for validation, test and predict (comment)
- Resizing from 32 x 32 to 96 x 96 (comment: MobileNetV2 works better with bigger pictures)
- Rescaling(1/127.5, offset -1): pixels 0..255 become -1..1 (comment: MobileNetV2's own scaling)

### Vehicle model and layers (build_model, vehicle_classifier.py lines 81-108)
- Base: MobileNetV2, input 96 x 96 x 3, include_top=False (drops its 1000-class layer), ImageNet weights
- base.trainable = False, and the base is called with training=False
- GlobalAveragePooling2D: the (3, 3, 1280) feature map becomes 1280 numbers
- Dense(1, sigmoid): one probability, vehicle or not
- Layer order: augmentation, Resizing, Rescaling, MobileNetV2, GlobalAveragePooling2D, Dense(1)

### Vehicle training settings (build_model and train, vehicle_classifier.py lines 105-107 and 114-127)
- Optimiser Adam with learning rate 1e-3, loss binary_crossentropy, metric accuracy
- EPOCHS = 10 as a maximum, BATCH_SIZE = 32
- EarlyStopping on val_loss with PATIENCE = 2 and restore_best_weights=True (goes back to the best epoch)
- keras.utils.set_random_seed(42)
- Prints the split sizes, the vehicle share in train, total and trainable parameter counts, and the epochs actually run

### Vehicle evaluation (train, vehicle_classifier.py lines 129-135)
- Scored on the test part, which the model has never seen (comment)
- A probability above THRESHOLD = 0.5 counts as vehicle
- Prints test accuracy
- Prints classification_report: precision, recall and F1 for "not vehicle" and "vehicle"
- Prints the confusion matrix (rows = truth, columns = the model's answer)

### Vehicle saving and prediction (train and predict_image, vehicle_classifier.py lines 137-138 and 144-151)
- The model is saved as vehicle_classifier.keras next to the script
- predict_image loads the saved model and loads the image at 32 x 32, the same size as training
- Batch shape (1, 32, 32, 3); resizing and rescaling happen inside the model
- Returns "vehicle" if the probability is above 0.5, else "not vehicle", plus the probability

### Type: medical image script (module docstring, project2_medical_image_cnn.py lines 1-30)
- Practice script with two models trained on the same images: a CNN classifier built from scratch and a U-Net segmentation model
- Classification gives one label per image; segmentation gives a label for every pixel (a mask)
- Data: generated sample data. The script draws synthetic 64 x 64 "scans" with a different pattern per class (docstring: real X-rays are private)
- 5 classes: Normal, Pneumonia, Lung Cancer, Tuberculosis, Pleural Effusion
- Keras / TensorFlow; runs as a script, with an optional FastAPI endpoint POST /predict
- Input: a 64 x 64 grayscale image. Output: disease, confidence, all probabilities, affected area percent, referral text

### Medical data (make_synthetic_scans, project2_medical_image_cnn.py lines 57-96)
- main calls it with 200 images per class: 1000 images, seed 42
- Each image: a grey background of 0.6 with Gaussian noise (std 0.05) and two darker ellipses as "lungs"
- Pattern per class: Pneumonia a cloudy patch, Lung Cancer one small bright nodule, Tuberculosis 4 small spots in the upper lung, Pleural Effusion a bright area at the bottom of a lung
- Normal has no pattern, so its mask is all zeros
- The mask is 1 where the pattern was drawn: this is what segmentation must learn (docstring)
- Returns images (N, 64, 64, 1) with values 0..1, integer labels 0..4, masks (N, 64, 64, 1)
- load_real_dataset (lines 99-107) reads one folder per class for real images; main does not call it

### Medical split and augmentation (split_data and augment, project2_medical_image_cnn.py lines 113-135)
- Images, labels and masks are split together: 70% train, 15% validation, 15% test
- Stratified on the label, random_state 42; 1000 images give 700 / 150 / 150
- No rescaling step: the synthetic images are already 0..1 (docstring)
- augment layer: RandomFlip horizontal, RandomRotation(0.05), RandomZoom(0.1)
- The augment layer is used inside the CNN classifier only, not in the U-Net

### CNN classifier layers (build_cnn_classifier, project2_medical_image_cnn.py lines 141-173)
- Input 64 x 64 x 1, then the augment layer
- 3 blocks with 32, 64 and 128 filters: Conv2D 3x3 (padding same, ReLU), BatchNormalization(momentum 0.9), MaxPooling2D(2)
- Image size goes 64, 32, 16, 8 through the three pooling layers
- Then Flatten, Dense(128, ReLU), Dropout(0.4), Dense(5, softmax)
- Compile: Adam with learning rate 1e-3, loss sparse_categorical_crossentropy (labels are integers 0..4), metric accuracy

### CNN classifier training and evaluation (train_classifier, project2_medical_image_cnn.py lines 235-253)
- Up to 20 epochs, batch size 32
- Class weights from compute_class_weight("balanced") are passed to fit (comment: rare classes get more weight in the loss)
- EarlyStopping(patience=5, restore_best_weights=True) (comment: stops when validation loss stops improving)
- Test set: classification_report (precision, recall, F1 per class) and the confusion matrix
- Saved as scan_classifier.keras

### U-Net layers (build_unet, project2_medical_image_cnn.py lines 193-222)
- conv_block: two Conv2D 3x3 layers, padding same, ReLU
- Encoder: conv blocks with 16, 32, 64 filters, each followed by MaxPooling2D (size 64, 32, 16, 8)
- Bottleneck: a conv block with 128 filters
- Decoder: Conv2DTranspose (2x2, stride 2) with 64, 32, 16 filters, each followed by a conv block
- Skip connections: each upsampled output is concatenated with the encoder output of the same size
- Output: Conv2D(1, 1x1, sigmoid), a probability per pixel. Compile: optimizer adam, loss bce_dice_loss, metric dice_coef

### U-Net loss and metrics (dice_coef, bce_dice_loss, iou_score, project2_medical_image_cnn.py lines 179-190 and 225-229)
- dice_coef (overlap of two masks, 1 = perfect): (2 x intersection + smooth) / (sum of true + sum of predicted + smooth), smooth = 1.0
- bce_dice_loss = mean binary cross-entropy per pixel + (1 - Dice)
- Docstring reason: it works well when the diseased area is tiny compared with the background (class imbalance)
- iou_score (intersection over union) = intersection / union of the two binary masks; 1.0 when the union is empty

### U-Net training and evaluation (train_unet, project2_medical_image_cnn.py lines 256-266)
- Input: the images. Target: the masks
- 6 epochs, batch size 16, validation on the validation images and masks, no early stopping callback
- Predictions above 0.5 become the binary mask
- Prints mean IoU and mean Dice over the test images
- Saved as scan_unet.keras

### Predict one scan (analyse_scan, project2_medical_image_cnn.py lines 272-284)
- The image is reshaped to (1, 64, 64, 1)
- The classifier returns 5 probabilities; the largest gives disease and confidence
- The U-Net output is thresholded at 0.5; affected_area_pct = 100 x the share of mask pixels
- refer_to is "Pulmonology" for every class except Normal, which gives "No referral needed"
- main (lines 315-332) runs data, split, both trainings, then analyse_scan on the first test image

### FastAPI endpoint (predict, project2_medical_image_cnn.py lines 291-309)
- App "Scan Analysis API" with POST /predict taking an uploaded image file; app = None if FastAPI is not installed
- Both models are loaded on the first request and kept in _models
- The U-Net is loaded with custom_objects for bce_dice_loss and dice_coef
- The upload is converted to grayscale, resized to 64 x 64 and divided by 255 (comment: same preprocessing as training)
- Returns the analyse_scan result


## 20. Medical cost prediction

Code: Experiments/langgraph/medical_projects/Linear_reg (project1_medical_cost_prediction.py)

### Type (module docstring, project1_medical_cost_prediction.py lines 1-26)
- Practice script. Supervised regression: predicts the amount a patient pays out of pocket (target patient_out_of_pocket)
- Models trained here with scikit-learn: LinearRegression, then Ridge and Lasso tuned with GridSearchCV
- Data: generated sample data. create_sample_data makes fake rows with numpy (docstring: real hospital data is private)
- Runs every step in order as a script; optional FastAPI endpoint POST /predict
- Input: procedure, age, treatment cost, three insurers and their premiums. Output: the estimated out-of-pocket amount

### Data (create_sample_data, project1_medical_cost_prediction.py lines 54-84)
- 3000 rows by default, numpy default_rng(42); each row is one past treatment
- 5 procedures, each with a base cost: Knee Surgery 12000, MRI Scan 1500, Appendectomy 9000, Cataract Surgery 4000, Physiotherapy 800
- treatment_cost = base cost times a random factor between 0.8 and 1.3; age is a random integer from 18 to 89
- Insurers: primary (Medicare, BlueCross, Aetna), secondary (Medicaid, Cigna, None), tertiary (TRICARE, None)
- Premium choices: primary 500 / 750 / 1000, secondary 0 / 250 / 500, tertiary 0 / 100
- Where the secondary or tertiary insurer is "None", its premium is set to 0

### Target and injected problems (create_sample_data, project1_medical_cost_prediction.py lines 86-106)
- The target follows a hidden linear rule that the model must learn (comment)
- Rule: 0.30 x treatment_cost, minus 0.60 x primary_premium, minus 0.80 x secondary_premium, minus 1.00 x tertiary_premium, plus 3.0 x age
- Plus a fixed negative amount per insurer (0 for "None") and Gaussian noise with std 150; the result is clipped at 0
- Problems added on purpose so the cleaning steps have something to fix (docstring): 60 duplicated rows
- Nulls in age (80 sampled rows) and in primary_insurer (40 sampled rows)
- Outliers: treatment_cost multiplied by 8 on 15 sampled rows

### EDA (run_eda, project1_medical_cost_prediction.py lines 112-121)
- EDA (exploratory data analysis: look at the data before modelling)
- Prints shape, data types, describe(), the number of duplicate rows and the nulls per column
- Prints the correlation of each numeric column with the target

### Cleaning (clean_data, project1_medical_cost_prediction.py lines 127-149)
- drop_duplicates removes repeated rows
- Numeric nulls are filled with the median (comment: the median is not pulled by outliers)
- Categorical nulls are filled with the mode (most frequent value)
- Outliers in treatment_cost: IQR method, limits Q1 - 1.5 x IQR and Q3 + 1.5 x IQR
- Outliers are capped with clip, not deleted (comment: big bills are real cases)
- Cleaning runs on the full dataset, before the train/test split (main, lines 318-327)

### Multicollinearity check (check_vif, project1_medical_cost_prediction.py lines 155-171)
- VIF (variance inflation factor: how much one feature is explained by the other features)
- Computed with statsmodels for the 5 numeric columns, after standardising them and adding a constant column
- The printed heading says a VIF above 5 is a problem
- It is a printout only: no column is dropped in the code
- Skipped with a message if statsmodels is not installed

### Features and encoding (build_preprocessor, project1_medical_cost_prediction.py lines 177-191)
- 4 categorical columns: procedure, primary_insurer, secondary_insurer, tertiary_insurer
- 5 numeric columns: age, treatment_cost, primary_premium, secondary_premium, tertiary_premium
- ColumnTransformer: OneHotEncoder(drop="first", handle_unknown="ignore") on the categorical columns (0/1 columns; the first category of each column is dropped)
- StandardScaler on the numeric columns: z = (x - mean) / std
- drop="first" avoids the dummy variable trap (docstring)
- The preprocessor is a step inside each Pipeline, so it is fitted on training data only (docstring: prevents data leakage)

### Split and baseline model (train, project1_medical_cost_prediction.py lines 218-236)
- X = the 9 feature columns, y = patient_out_of_pocket
- train_test_split with test_size 0.2 and random_state 42: 80% train, 20% test
- Baseline: a Pipeline of the preprocessor and LinearRegression (ordinary least squares)
- 5-fold cross_val_score on the training set with scoring r2; prints the mean and the standard deviation

### Ridge and Lasso tuning (train, project1_medical_cost_prediction.py lines 238-252)
- Ridge (L2 penalty: shrinks all weights) and Lasso (L1 penalty: can set weights to exactly 0), as the comments explain
- Each sits in its own Pipeline with the preprocessor; Lasso uses max_iter=10000
- GridSearchCV over alpha (penalty strength) in [0.01, 0.1, 1, 10, 100]
- cv=5, scoring neg_mean_absolute_error
- The best alpha of each grid is printed; its best estimator goes through evaluate, like the baseline (no cross_val_score for these two)

### Evaluation and model choice (evaluate and train, project1_medical_cost_prediction.py lines 194-212 and 254-267)
- Metrics per model: train R2, test R2, test MAE, test RMSE (square root of the mean squared error)
- Train R2 next to test R2 is the overfitting check (docstring)
- The model with the lowest test MAE among the three is picked
- Prints its coefficients with the feature names from get_feature_names_out
- Prints the mean of the test residuals (comment: should be about 0)

### Saving and single prediction (save_model and predict_one, project1_medical_cost_prediction.py lines 273-279)
- joblib.dump saves the whole Pipeline as medical_cost_model.joblib: preprocessing and model in one file
- predict_one turns one patient dict into a one-row DataFrame and returns the prediction as a float
- main (lines 318-335) ends with one example patient passed to predict_one

### FastAPI endpoint (PatientRequest and predict, project1_medical_cost_prediction.py lines 287-312)
- App "Medical Cost Prediction API" with POST /predict; app = None if FastAPI is not installed
- PatientRequest is a Pydantic model with the 9 input fields and example values
- The model is loaded once with joblib.load and kept in _model_cache
- Returns estimated_patient_out_of_pocket: the prediction, floored at 0 and rounded to 2 decimals


