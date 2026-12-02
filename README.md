## Hi, I'm Divya 👋

**AI / ML Engineer** in Bengaluru, working on **computer vision for sports video** and **LLM-powered automation**.

- 🏸 2 years building sports-video AI in production (badminton and cricket): shuttle/ball tracking (TrackNetV3/V4), Transformer stroke recognition (BST, TemPose), YOLO + MMPose pose analytics, automatic rally highlights with live stroke captions, and the evaluation tooling to improve them
- 🤖 Now building LLM agents that talk to customers on WhatsApp and voice: Claude/OpenAI APIs, structured outputs, webhooks, human hand-off
- 📈 Earlier: explainable credit scoring (XGBoost + SHAP, MAE 13 → 3.0) and churn prediction

### 🏸 Sports video AI

| Project | What it does | Stack |
|---|---|---|
| [**shuttle-tracknet**](https://github.com/divyajnanakshi-cloud/shuttle-tracknet) | Shuttlecock tracking with a TrackNet-style heatmap network, trajectory cleaning, rally/hit detection, IoU rally evaluation and highlight reels | PyTorch · OpenCV |
| [**badminton-stroke-transformer**](https://github.com/divyajnanakshi-cloud/badminton-stroke-transformer) | Stroke-type recognition from both players' poses and the shuttle trajectory with a BST-style Transformer, plus confusion-pair error-review videos | PyTorch · MMPose |
| [**badminton-player-analytics**](https://github.com/divyajnanakshi-cloud/badminton-player-analytics) | Player detection and tracking, pose, court calibration and footwork metrics (distance, speed, coverage, split-steps) | YOLO · ByteTrack · MMPose |
| [**cricket-bowling-analytics**](https://github.com/divyajnanakshi-cloud/cricket-bowling-analytics) | Bowler pose through the delivery, phase segmentation, elbow/knee angles, release point and ball tracking | MMPose · YOLO · OpenCV |
| [**swinbert-stroke-classification**](https://github.com/divyajnanakshi-cloud/swinbert-stroke-classification) | Grades badminton lift technique on 10 attributes from video with a TimeSformer encoder + GPT-2 decoder | Hugging Face · PyTorch |

### 🤖 LLMs and applied ML

| Project | What it does | Stack |
|---|---|---|
| [**multimodal-rag-pipeline**](https://github.com/divyajnanakshi-cloud/multimodal-rag-pipeline) | RAG over PDFs and Markdown with text and image retrieval; compares four retrieval designs | Sentence-Transformers · CLIP · FAISS · GPT |
| [**brain-tumour-mri-classifier**](https://github.com/divyajnanakshi-cloud/brain-tumour-mri-classifier) | MRI tumour classifier web app (90% test accuracy) with Grad-CAM heatmaps and LLM explanations | TensorFlow · VGG19 · Flask |
| [**sign-language-to-caption**](https://github.com/divyajnanakshi-cloud/sign-language-to-caption) | Sign recognition from video: skeleton keyframes + BiLSTM, and CNN features + GRU | PyTorch · Keras |
| [**credit-risk-scoring-app**](https://github.com/divyajnanakshi-cloud/credit-risk-scoring-app) | Credit score prediction, risk tiers and SHAP explanations in a Flask app | scikit-learn · SHAP · Flask |
| [**phishing-detector**](https://github.com/divyajnanakshi-cloud/phishing-detector) | Chrome extension that flags phishing sites with whitelist, homoglyph and logo-hash checks | JavaScript · Manifest V3 |

### Tech I use

`Python` `PyTorch` `TensorFlow` `OpenCV` `YOLO` `MMPose` `Transformers` `Hugging Face` `scikit-learn` `XGBoost` `Claude API` `OpenAI API` `RAG` `LangChain` `FAISS` `Node.js` `Express` `Flask` `PostgreSQL` `MongoDB` `Linux`

### Reach me

[LinkedIn](https://linkedin.com/in/divya-jnankshi-645ab6308) · divyajnanakshi@gmail.com
