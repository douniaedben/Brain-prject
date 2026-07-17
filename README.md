### 🧠 The Problem Solved

* **The Main Goal:** Correctly matching brain activity (**EEG signals**) to the actual speech a person is listening to (**continuous acoustic stimulus**) out of a choice of 5 competing audio candidates.
* **Generalization Improvements:** V9 specifically fixes bugs in the training pipeline to prevent the model from memorizing data shortcuts, improving its accuracy on completely unseen test data.

---

### 🛠️ Main Techniques Used

* **Dual Encoders & Cross-Attention:** Learns explicit bidirectional mappings ($EEG \leftrightarrow Speech$) to project both modalities into a shared, comparable vector space.
* **Hybrid Contrastive Loss:** Uses **InfoNCE** combined with **Margin Ranking Loss** to pull matching EEG-Speech pairs closer together while pushing incorrect candidates away.
* **Dynamic Hard-Negative Curriculum:** Starts training on easy, random negative candidates and transitions into a hard phase using a dynamic, epoch-seeded cosine similarity pool to ensure diversity.
* **Strict Batch Balancing:** Employs a custom balanced rotation sampler to ensure every batch contains an exactly equal class distribution with no temporal data leakage.
* **Robust Regularization:** Uses **SpecAugment-style time masking**, Instance Normalization, Dropout (0.35), and Stochastic Depth Regularization (0.1) to eliminate over-engineering and overfitting.

---

### 📊 Dataset Used

* **Core Data:** Utilizes **EEG signals** and corresponding **acoustic speech stimuli** extracted from the **SparKUL** dataset.
* **Evaluation Structure:** Uses 5-way decision pipelines with temporal story-matched negatives to ensure rigorous, shortcut-free testing.
