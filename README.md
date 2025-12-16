# LLM-Based Material Ontology for High Entropy Alloys (HEA)

## 📄 Abstract

High Entropy Alloys (HEAs) represent a major shift in materials science, offering exceptional properties like high strength and fracture toughness. However, critical data regarding these materials is often "trapped" in unstructured scientific literature, creating a bottleneck for discovery.

This project implements a comprehensive **Material Ontology** and structured knowledge base by automating the extraction of factual "triplets" (e.g., `Alloy -> Property -> Value`) from scientific abstracts. The system utilizes a hybrid pipeline combining **Large Language Models (LLMs)** for pre-annotation and a custom **spaCy NER model** for precise entity recognition.

## 🚀 Key Features

* **Hybrid AI Pipeline:** Combines the generative capabilities of `distilgpt2` with the efficiency of a custom trained `spaCy` model.
* **Automated Triplet Extraction:** Converts unstructured text into structured factual triplets (e.g., `(Alloy, has_property, Property)`).
* **Resource Efficient:** Designed to run on standard hardware by training a lightweight NER model from scratch rather than fine-tuning massive transformers.
* **High Precision NER:** The custom model achieved an **F1-score of 0.893** on entity recognition.

## 🛠️ Methodology

The project follows a four-phase implementation pipeline:

### Phase 1: Dataset Curation
* **LLM Pre-annotation:** Uses `distilgpt2` (a lightweight Transformer) to generate initial entity labels from raw abstracts.
* **Manual Verification:** A "human-in-the-loop" process cross-checks the LLM output to create a high-quality "Gold Standard" curated dataset.

### Phase 2: NER Model Training
* **Custom Training:** A blank `spaCy` NER model is trained from scratch for 100 iterations on the curated dataset.
* **Target Entities:** The model is trained to recognize four specific labels:
    * `HighEntropyAlloy`
    * `ProcessingMethod`
    * `MechanicalProperty`
    * `PropertyValue`

### Phase 3: Knowledge Base Construction
* **Relational Algorithm:** A deterministic custom function links identified entities to build factual triplets.
* **Logic:** It identifies the main alloy "subject" and attaches properties and values to create the final structured output.

### Phase 4: Analysis & Evaluation
* **End-to-End Testing:** The generated triplets are compared against a ground truth set to calculate Micro-Precision, Micro-Recall, and Micro-F1 scores.

## 📊 Results

### 1. NER Model Performance
The custom spaCy model demonstrated outstanding performance on the validation set:
* **Precision:** 0.915
* **Recall:** 0.871
* **F1-Score:** 0.893
* *Note:* The model achieved a **perfect F1-score of 1.000** for extracting `MechanicalProperty` entities.

### 2. End-to-End Triplet Extraction
The final system evaluation yielded the following micro-averaged metrics:
* **Micro-Precision:** 0.6552
* **Micro-Recall:** 0.7917
* **Micro-F1 Score:** 0.7170

The high recall indicates the system successfully locates most real information, while the precision suggests room for improvement in reducing false positives in the relational algorithm.


