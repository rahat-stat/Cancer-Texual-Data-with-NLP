🧬 Cancer Textual Data Emotion Analysis

This project focuses on analyzing emotional patterns in cancer-related textual data using advanced Natural Language Processing (NLP) techniques. The study aims to understand emotional tone, supportive narratives, and treatment-specific emotional responses from medical and patient-related texts.

🎯 Project Objectives

Clean and preprocess large-scale cancer-related textual datasets

Perform emotion detection using multiple NLP models

Identify positive and supportive patient narratives

Analyze emotional distribution across cancer treatment types

Visualize segmented emotional patterns for treatment categories

📊 Models Used

This project integrates multiple emotion detection approaches to ensure robust and comparative analysis:

🔹 T5 Emotion Classification

Transformer-based text-to-text framework

Detects core emotions such as:

Sadness

Fear

Joy

Anger

Surprise

🔹 NRCLex Emotion Analysis

Lexicon-based emotion detection

Extracts eight emotional categories:

Trust

Disgust

Anticipation

Fear

Sadness

Joy

Anger

Surprise

🔹 DistilBERT GoEmotion

Lightweight transformer model trained on GoEmotion dataset

Provides multi-label emotion classification with high contextual understanding

🧹 Data Preprocessing

The textual dataset was cleaned and prepared through several steps:

Removal of noise and irrelevant symbols

Preservation of original casing for contextual accuracy

Sentence-level segmentation

Removal of meaningless tokens while retaining semantic content

💬 Supportive Narrative Extraction

The project identifies highly positive and emotionally supportive sentences from cancer-related texts. These narratives help understand:

Emotional reassurance in medical communication

Patient encouragement patterns

Doctor-patient empathy indicators

🏥 Treatment-Wise Emotion Segmentation

Emotions were analyzed based on cancer treatment categories, including:

Chemotherapy

Surgery

Radiation Therapy

Targeted Therapy

Clinical Trials

Diagnosis

Palliative Care

Segmented visualization highlights how emotional tone varies across treatment types.

📈 Visualization

The project generates segmented bar plots that:

Show emotion distribution at sentence level

Display treatment-specific emotional contributions

Provide comparative emotional trends across treatment categories

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib / Seaborn

Transformers (HuggingFace)

NRCLex

NLTK / Regex

T5 Models

DistilBERT GoEmotion

📂 Project Workflow
Raw Text Data
     ↓
Text Cleaning & Preprocessing
     ↓
Sentence Segmentation
     ↓
Emotion Detection (T5, NRCLex, GoEmotion)
     ↓
Supportive Narrative Extraction
     ↓
Treatment-Wise Emotion Mapping
     ↓
Visualization & Analysis

🚀 How to Run
1️⃣ Clone Repository
git clone https://github.com/your-username/repository-name.git

2️⃣ Install Requirements
pip install -r requirements.txt

3️⃣ Run Analysis

Execute the main notebook or script to perform:

Text preprocessing

Emotion detection

Narrative extraction

Visualization generation

📌 Applications

Understanding patient emotional experiences

Measuring empathy in healthcare communication

Supporting psycho-oncology research

Improving patient-centered cancer care

📚 Future Improvements

Integration of real-time clinical conversation analysis

Inclusion of multilingual cancer datasets

Advanced topic-emotion joint modeling

Deep contextual sentiment explanation

🤝 Contribution

Contributions, suggestions, and improvements are welcome. Feel free to submit pull requests or open issues.

📜 License

This project is intended for research and educational purposes. If you are using this, acknowledge this page.
