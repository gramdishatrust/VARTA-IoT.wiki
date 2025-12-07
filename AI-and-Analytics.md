The intelligence layer of VARTA uses an AI model that works like a digital farming expert. It relies on modern language models to understand questions and give clear, practical advice for natural farming

## 🧠 The AI Model: Natural Farming QA  
We have developed a custom fine-tuned model based on Google's Gemma 3 1B. This lightweight yet powerful model has been specifically trained to understand and answer questions related to sustainable agriculture and natural farming techniques.

## 🔑 Key Features

* **Base Model**: google/gemma-3-1b-it (Instruction Tuned).
* **Domain**: Natural Farming, Composting, Sustainable Agriculture.
* **Capability**: Generates human-like explanations and actionable advice for farmers.
* **Deployment**: Optimized for cloud deployment with potential for edge execution due to its 1B parameter size.

## ⚙️ Training Pipeline  
The model undergoes a Supervised Fine-Tuning (SFT) process to adapt its general knowledge to the specific domain of agriculture.

### 1. Dataset Preparation
The foundation of the model is a curated dataset (nf_dataset_augmented.jsonl) containing high-quality Question-Answer pairs.

* **Format**: JSON Lines (JSONL).
* **Structure**: Conversational format with user (question) and assistant (answer) roles.
* **Content**: Covers topics like soil health, crop rotation, pest management, and organic fertilizers.

### 2. Fine-Tuning Process
We utilize the TRL (Transformer Reinforcement Learning) library from Hugging Face for efficient training.

* **Framework**: PyTorch & Hugging Face Transformers.
* **Optimizer**: adamw_torch_fused for memory efficiency.
* **Precision**: Mixed precision training (BF16) to accelerate computation on GPUs.
* **Strategy**: The model is trained over multiple epochs (default: 3) to minimize loss and improve answer relevance.

### 3. Evaluation
The model is rigorously tested using standard NLP metrics to ensure quality:

* **BLEU & ROUGE**: Measures the overlap between generated answers and reference expert answers.
* **BERTScore**: Evaluates the semantic similarity of the responses.
* **Interactive Testing**: Manual validation through a chat interface to ensure tone and accuracy.

## 🔗 Integration with VARTA
This AI model serves as the "Brain" of the VARTA advisory system:

1. **Farmer Query**: A farmer asks a question via the mobile app (e.g., "How do I fix nitrogen deficiency naturally?").
2. **Contextual Analysis**: The system can combine this query with real-time sensor data (Soil Moisture, Temperature) stored in Firebase.
3. **Advisory Generation**: The Gemma model processes the query (potentially enriched with sensor context) and generates a tailored response.
4. **Delivery**: The advice is pushed back to the [HimSHIKHAR app](https://play.google.com/store/apps/details?id=com.suspnf.him_shikhar&pcampaignid=web_share).

## 📊 Future Analytics
While the current AI focuses on Knowledge Retrieval (QA), the roadmap includes predictive analytics:

* **Irrigation Forecasting**: Using LSTM/Regression models on historical soil moisture data to predict drought stress.
* **Disease Prediction**: Correlating temperature/humidity trends with known pathogen growth conditions to issue early warnings.

## 📂 Repository & Resources
The complete training code and notebooks are available in the AI repository:

* **Repo**: [prikshitkverma/Gemma_fine_tuning](https://github.com/prikshitkverma/Gemma_fine_tuning)
* **Key Notebooks**: gemini_1b_it_val.ipynb (Training & Validation Script).