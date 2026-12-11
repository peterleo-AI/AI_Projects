# Projects table

Built on 2026-12-11 by reading the code in each folder under `Projects`. Nothing was run. Model names are as written in the code. Dated copies of the same project are merged into one row.

- [My projects](#my-projects): 45 rows
- [Confirm before listing](#confirm-before-listing): 3 rows
- [Practice and study work](#practice-and-study-work): 6 rows
- [Not in the tables](#not-in-the-tables)
- [Keys written in code](#keys-written-in-code)

## My projects

| Category | Topic | Framework | Model used | What it means |
|---|---|---|---|---|
| Document AI | Custom-trained OCR extraction | FastAPI, Azure Document Intelligence SDK, Azure AI Translator, Tesseract, PyMuPDF, rapidfuzz | Azure custom extraction models (6 UAE card sides; Abu Dhabi, Dubai, Sharjah police reports) | UAE OCR API (OCR/UAE_OCR_27_08, OCR/8-5_OCR_AI): reads UAE police reports and licence, residence and vehicle cards, and matches insurer names to codes. |
| Document AI | Custom-trained OCR extraction, PDF layout parsing | FastAPI, Azure Document Intelligence SDK, Azure AI Translator, PyMuPDF | Azure custom models (Qatar driving licence, residency permit, vehicle registration, doctor licence); Azure prebuilt-layout | Doha OCR API (OCR/DOHA_OCR): reads Qatar cards and Arabic police accident reports. |
| Document AI | Training data for custom extraction models | Streamlit, Pillow, PyMuPDF, arabic_reshaper, python-bidi | None (prepares data for the Azure custom models) | Labelling app and synthetic report generator (OCR/DOHA_OCR/annotation and synthetic): draws field boxes on scans and makes synthetic police-report PDFs for training. |
| Document AI | Query-field extraction (no training) | FastAPI, Azure Document Intelligence SDK, Azure AI Translator, pytest | Azure prebuilt-layout with query fields | Query OCR API (OCR/4-8-Query_OCR): pulls named fields from licences, IDs, vehicle cards and trade licences without a trained model. |
| Document AI | Hybrid OCR + LLM extraction | FastAPI, ultralytics, Azure Document Intelligence SDK, OpenAI client, OpenCV, HashiCorp Vault client | YOLO (yolo-multipage-OCR-cls.pt), Azure prebuilt-read, Qwen (served as "qwen") | AI OCR (OCR/5056_AI_OCR): YOLO crops the card, Azure reads the text, keywords confirm the type, and an LLM maps the text to JSON fields. |
| Document AI | Document classification by OCR keywords | FastAPI, Streamlit, ultralytics, transformers, RapidOCR, Azure Document Intelligence SDK, rapidfuzz, OpenCV | TinyCLIP, YOLO (best.pt), RapidOCR, Azure prebuilt-read | TextMatch OCR Suite (OCR/UAE_OCR_Multidoc): drops car photos, crops each document, finds its type by fuzzy keyword match, and checks expiry and blur. |
| Document AI | OCR + face verification | FastAPI, Streamlit, PyQt5, RapidOCR, DeepFace, OpenCV, rapidfuzz | DeepFace ArcFace, RapidOCR | KYC validation (KYC): identifies the ID document, checks expiry and resolution, and matches the ID photo to a selfie. |
| Document AI | OCR + regex rules | FastAPI, PyMuPDF, RapidOCR (ONNX Runtime) | arabic_PP-OCRv5_rec_mobile.onnx | Trade licence V2 (Trade_license/Anoud_fastpai_apps): reads trade licences offline with OCR and label rules, no LLM. |
| Document AI | Cloud layout + key-value extraction | FastAPI, Azure Document Intelligence SDK | Azure prebuilt-layout with key-value pairs and query fields | Trade licence V3 and Sharjah POC (Trade_license/Anoud_fastpai_apps, Azure_POC_29_10_2026): maps Azure key-value pairs and tables to licence fields; the POC reads each field three ways and votes. |
| Document AI | Rules first, LLM for missing fields | PyMuPDF, RapidOCR, PaddleOCR, Tesseract, OpenAI client, Pydantic | gemma-4-E2B-it GGUF on llama.cpp; qwen2.5:3b on Ollama | Trade licence hybrid extractor (Trade_license/llm approaches, Experiments/Github/projects/trade-license-extractor): regex and label anchors fill most fields; a local model is asked only for the rest. |
| Document AI | Table detection and structure recognition | OpenCV, PyMuPDF, RapidOCR, rapid_table, wired_table_rec, PaddleOCR | SLANet_plus, wired-table UNet, YOLO table detector, PP-DocLayoutV3 | Trade licence tables (Trade_license/rapid_wired_table_26_10_2026): finds ruled and borderless tables and rebuilds their rows and cells. |
| Document AI | Prebuilt invoice model + rules | Azure Document Intelligence SDK, pandas, PyMuPDF | Azure prebuilt-invoice with query fields | Garage invoice extraction (Invoice_DI): pulls the vehicle header and every line item, and labels each row as part, labour, paint or other. |
| Document AI | Layout-aware model fine-tuning | transformers, PyTorch, Azure Document Intelligence SDK | microsoft/layoutlmv3-base (fine-tuned, 7 labels), microsoft/layoutlm-base-uncased | Driving licence key-field model (Experiments/Custom model training_02_04): fine-tunes LayoutLM to tag name, date of birth, nationality and licence number. |
| Document AI | OCR engine comparison | PaddleOCR, Tesseract, Google Cloud Vision, Azure Document Intelligence, OpenCV, segment_anything, layoutparser | SAM vit_b, PubLayNet Mask R-CNN, dslim/bert-base-NER | Early ID-document R&D (Experiments/Initial): compares OCR engines and ways to segment documents in photos. |
| Document AI | Document forgery checks | PyMuPDF, OpenCV, imagehash, RapidOCR, rapidfuzz, transformers | conditional-DETR signature detector, RapidOCR | Forensic checks notebook (Forensics/documents): about 15 checks such as PDF edits, reused stamps, invoice arithmetic and check digits, scored on generated forged samples. |
| Document AI | Skew correction (classical computer vision) | OpenCV, NumPy | None | Deskew (Experiments/deskew): finds and corrects the tilt of a scanned card using contours and Hough lines. |
| Generative AI / LLM | Vision-LLM document extraction | FastAPI, ultralytics, LangChain, OpenAI client, google-genai, pypdfium2 | Qwen3-VL-4B-Instruct, gemini-3-flash-preview, Llama-4-Scout-17B, glm-ocr; YOLO splitter | VL OCR API (OCR/VL_version_OCR, Experiments/Recheck): splits multi-document uploads, then a vision model classifies each document and fills a JSON schema for UAE, Oman, Kuwait, Qatar and passports. |
| Generative AI / LLM | Small vision models on CPU | FastAPI, ultralytics, Ollama, llama-cpp-python, transformers, Pydantic | OvisOCR2 GGUF, LFM2.5-VL-450M GGUF, gemma-4-E2B-it, Qwen2-VL-2B-Instruct | Local small-model OCR (OCR/1-7-2026_gemma, Experiments/Local qwen2b model): tests whether small local models can read cards without a GPU. |
| Generative AI / LLM | Vision-LLM fine-tuning (QLoRA) | Unsloth, Hugging Face datasets, LangChain, Streamlit, Pydantic | Teacher: Qwen3.5-122B-A10B; student: gemma-4-E2B-it (4-bit, LoRA r=16) | Fine-tune dataset and training (OCR/unsloth_version): a large model labels card images, people review them, and a small Gemma model is fine-tuned; includes a report on why the first run failed. |
| Generative AI / LLM | Structured output from a vision LLM | FastAPI, google-genai, LangChain, Pydantic | gemini-3.5-flash-lite | VCC and Hiyaza extraction (OCR/VCC_OCR): pulls typed JSON fields from vehicle clearance and possession certificates. |
| Generative AI / LLM | Vision-LLM only extraction | OpenAI client, PyMuPDF | qwen2.5vl:3b (llama.cpp or Ollama) | Trade licence VL-only extractor (Trade_license/llm approaches): page images and zoomed strips go to the model, with no OCR. |
| Generative AI / LLM | RAG extraction (BM25 + embeddings) | fastembed, own BM25, httpx to Ollama | paraphrase-multilingual-MiniLM-L12-v2, qwen2.5:3b | Trade licence RAG extractor (Trade_license/llm approaches/rag_extractor): retrieves the best text chunks per field and drops answers not found in them. |
| Generative AI / LLM | LLM summarisation (map-reduce) | difflib, LangChain, google-genai, Pydantic | gemini-2.5-flash-lite, Qwen3-VL-4B-Instruct | Code diff summariser (code_summary): compares two files or folders and reports the meaningful changes. |
| Generative AI / LLM | LLM document editing | python-docx, OpenAI client, Pydantic | Qwen3.6-35B-A3B | Broker slip to policy (PNC/30_11_2026/cross_check/slip_demo): turns an edited broker slip into a clean quotation slip and policy document. |
| Generative AI / LLM | Multimodal chat app | Streamlit, OpenAI client, PyMuPDF | Qwen3-VL-4B-Instruct | Local AI chat (Local_ai_agent): chat with login, saved history and image or PDF attachments. |
| Speech AI | Audio to structured data with an LLM | Streamlit, streamlit-mic-recorder, google-genai | gemini-3.1-flash-lite-preview | Voice form (SpeechToText): a recorded voice note becomes vehicle-form fields in an editable table. |
| Agentic AI | Multi-agent systems | LangGraph, Keras, PyTorch, Azure Document Intelligence SDK, google-genai, pymongo, FAISS, fastembed, Ollama | MobileNetV2, DINOv2-base, 6 Azure custom models, gemini-3.5-flash-lite, qwen2.5-coder:3b | Claim intake flow (Experiments/langgraph/claim_intake_poc): nine agents take claim files from forensic check to a claim assessment. |
| Agentic AI | Multi-agent text-to-query | OpenAI client to Ollama, pymongo, scikit-learn (TF-IDF) | qwen2.5-coder:3b | Claims query agents (Experiments/langgraph/medical_projects/Multi_agent): turns a question into a MongoDB query, validates it and runs it. |
| Deep Learning / Computer Vision | Image embeddings + Logistic Regression | PyTorch, transformers, scikit-learn, FastAPI | DINOv2-base + LogisticRegression | Document type classifier (classification/CNN): sorts card images into 6 classes and rejects low-confidence ones. |
| Deep Learning / Computer Vision | Embedding similarity, duplicate removal | transformers, PyTorch, imagehash | facebook/dinov2-large | Document sorter (Experiments/seggregate all docs): sorts mixed claim documents into class folders by similarity to class examples. |
| Deep Learning / Computer Vision | Object detection + zero-shot routing | ultralytics, transformers, PyMuPDF, extract_msg | YOLO (best.pt), TinyCLIP | Claim attachment intake (classification/test.ipynb): unpacks email attachments, crops documents, and routes each crop to car, car part, ID card or other. |
| Deep Learning / Computer Vision | Object detection (YOLO training) | ultralytics | yolov8s fine-tuned (3 document classes) | Document detector (Experiments/Initial): finds ID documents in photos; labels converted from LabelMe. |
| Deep Learning / Computer Vision | Oriented-box detection | ultralytics, OpenCV | yolov8n-obb fine-tuned | Card detector (Experiments/Yolo detection): trained on synthetic cards, then crops and straightens the card. |
| Deep Learning / Computer Vision | Salient-object segmentation, zero-shot detection | ONNX Runtime, OpenCV, ultralytics, transformers, torchvision | U²-Net, YOLO-World v2, OWLv2, DeepLabV3-MobileNetV3 (fine-tuned) | Card detection study (Experiments/doc_detection): compares 5 ways to find cards on any background, with CPU timings. |
| Deep Learning / Computer Vision | Object detection (YOLO training) | ultralytics, LabelMe | yolov8s fine-tuned (dent, crack) | Car damage detector (Experiments/YOLO/labelme to yolo format): trained on Colab from LabelMe labels. |
| Deep Learning / Computer Vision | Segmentation dataset annotation | LabelMe | None | Car damage labelling (Annotation/batch_5): polygon labels in 7 damage classes. |
| Deep Learning / Computer Vision | AI-generated image detection | FastAPI, PyMuPDF, OpenCV, imagehash, transformers | Smogy/SMOGY-Ai-images-detector (earlier versions: DenseNet121, Ateeqq SigLIP detector) | Claim forensics API (Forensics): flags blank, duplicate and AI-generated pages in claim PDFs. |
| Deep Learning / Computer Vision | Model benchmarking | PyTorch, timm, transformers, openpyxl | 6 public AI-image detectors (Ateeqq, dima806, capcheck, a DenseNet121, a DINOv2 and a Swin-Tiny model) | Detector comparison (Forensics/documents/model_comparison): scores detectors on ID-card images, including JPEG and resize tests. |
| Computer Vision / Fraud Checks | Image forensics (rules) | FastAPI, Flask, OpenCV, Pillow, piexif, cryptography, pytesseract | None (rules); Tesseract for OCR | Image authenticity checks (Forensics/image-authenticity-api, Forensics/diwkk, Experiments/file analyser): checks signatures, EXIF edit traces and compression traces, and returns a verdict with evidence. |
| Classical Machine Learning | Anomaly detection | pandas, scikit-learn, gensim | IsolationForest, Word2Vec, PCA | Health-claims anomalies (Medical/30-03-2026_Phase-1): flags diagnosis-to-drug mismatches and unusual usage or cost. |
| Classical Machine Learning | Association rule mining | mlxtend, pandas, FastAPI | Apriori | Clause recommender by rules (PNC/08_09_2026/ARM): suggests insurance clauses for a business activity from past underwriting data. |
| Classical Machine Learning | Anomaly and outlier detection | scikit-learn, rapidfuzz, openpyxl | IsolationForest, RandomForestClassifier, HuberRegressor, NearestNeighbors | Fleet sheet checks (PNC/30_11_2026/cross_check/fleet_anomaly): flags unusual rows and cells in fleet Excel files. |
| NLP | Semantic search + LLM ranking | sentence-transformers, FAISS, FastAPI, Streamlit, google-genai | all-MiniLM-L6-v2, gemini-2.5-flash-lite | Clause recommender (PNC/08_09_2026): finds similar past business activities, scores their clauses, and an LLM ranks them. |
| NLP | Custom NER + spell correction | spaCy, symspellpy | spaCy NER trained from blank (Nationality, date, name) | OCR text clean-up (Experiments/custom spacy): NER that tolerates OCR spelling errors, with dictionary spell correction. |
| Data Quality | Fuzzy string matching | rapidfuzz, openpyxl, FastAPI, Streamlit | None | Fleet Excel codes (PNC/30_11_2026/motor_fleet_8_12_2026): corrects typed values to master codes and highlights ones needing review. |

## Confirm before listing

These are in the folders but look like team or inherited code (deploy files, "uat" copies of an existing service). The code does not show who wrote them.

| Category | Topic | Framework | Model used | What it means |
|---|---|---|---|---|
| Deep Learning / Computer Vision | Detection and segmentation with sliced inference | FastAPI, ultralytics, SAHI, timm, EasyOCR, google-genai | YOLO11 damage and parts models, YOLOE, EfficientNet-B3, gemini-2.5-flash | Vehicle damage detection API (Experiments/YOLO/vehicle-damage-detection-api-dev_V11): finds car views, damage and parts, reads plates, and estimates repair cost. |
| Document AI | OCR + rules + NER | Flask, Google Cloud Vision, RapidOCR, Tesseract, flair, NLTK | Google Cloud Vision OCR, flair ner-english-ontonotes-fast; Azure prebuilt-layout in the Azure copy | Retail insurance OCR API (OCR/Try-vision ocr, OCR/azure+tryvision): extracts fields from Gulf cards, passports, police reports and invoices; the Azure copy swaps the OCR engine through an adapter. |
| Document AI | OCR + coordinate layout rules | FastAPI, Google Cloud Vision, PyMuPDF | Google Cloud Vision OCR | Police report APIs (OCR/Try-vision ocr/police_report_apis): turns Sharjah, Abu Dhabi, Dubai and Doha accident reports into JSON. |

## Practice and study work

| Category | Topic | Framework | Model used | What it means |
|---|---|---|---|---|
| Classical Machine Learning | Linear Regression | scikit-learn | LinearRegression, Ridge, Lasso | Medical cost prediction on made-up data (Experiments/langgraph/medical_projects/Linear_reg). |
| Classical Machine Learning | Poisson regression | statsmodels | GLM, Poisson family | Toy claim-frequency model on 8 rows (Trade_license/workbook.ipynb). |
| Time Series | ARIMA / SARIMA forecasting | statsmodels | SARIMAX | Monthly cost forecasting on made-up data (Experiments/langgraph/medical_projects/others). |
| Deep Learning / Computer Vision | CNN, transfer learning, U-Net | Keras (TensorFlow) | MobileNetV2, small CNN, U-Net | Vehicle-or-not classifier and medical image practice (Experiments/langgraph/medical_projects/CNN). |
| NLP | Text preprocessing to transformers | NLTK, spaCy, scikit-learn, gensim, PyTorch, transformers | MultinomialNB, LogisticRegression, GloVe, RNN/LSTM, bert-base-uncased | Five NLP labs and a BERT classification script (Experiments/NLP, Experiments/langgraph/medical_projects/others). |
| Generative AI / LLM | RAG | sentence-transformers, FAISS, LangChain, rank_bm25 | all-MiniLM-L6-v2, gemini-2.5-flash, qwen3:0.6b | Four RAG exercises over insurance policy text (Experiments/RAG). |

## Not in the tables

- **Other people's code:** the TruFor clone, the lynote detector copy, the Swin-Tiny detector clone, a colleague's repo inside Experiments/Recheck, and the Java GenAI backend in code_summary (used only as test input for the diff summariser).
- **Production archives:** not unpacked. By file names they are releases of the projects above. "Claim Duplication Detector.7z" and "Claim_Automation_postman.7z" could not be matched to a folder.
- **Scratch notebooks:** Master.ipynb, test.ipynb and the workbook notebooks repeat pieces of the projects above.
- **Word documents:** none of the .docx files were read.

## Keys written in code

Keys are typed directly into these files. Do not upload them as they are, and consider replacing the keys.

- OCR/unsloth_version/OCR training.ipynb (Hugging Face tokens and an API key)
- Experiments/Initial/utils.py (Azure and model-server keys)
- Experiments/YOLO/vehicle-damage-detection-api-dev_V11 (a Gemini key in two files)
- Forensics/debug.ipynb (a database connection string)
- Service-account key files (JSON) in the Try-vision ocr, azure+tryvision and VL_version_OCR folders
