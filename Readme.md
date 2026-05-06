# 📄 Research Paper Recommendation System (End-to-End ML Deployment)

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Tech Stack](https://img.shields.io/badge/Tech-NLP%2FML%2FStreamlit-orange)
![Deployment](https://img.shields.io/badge/Deployment-Cloud%20Platform-red)

## 📝 Project Description

This project is a **full-stack Machine Learning (ML) application** designed for research paper recommendation. It demonstrates a complete **MLOps workflow**, encompassing data processing, NLP model training, and deployment as a live, functional web service.

The application's core function operates on the principle of **semantic similarity**. A user inputs a paper title or abstract, and the system uses **pre-trained NLP embeddings** to generate a forecast of the top **N most relevant papers** from the database, delivering the results via an interactive Streamlit UI.

---

🔗 Live Application
You can view and interact with the deployed application at the following link:

**Live URL:** [Reserch Peper Recommonder](https://ai-research-paper-finder.streamlit.app/)

---

## 🛠️ Key Tools and Technologies Used

The project utilizes a modern Python-based stack, emphasizing performance and reliability:

| Tool/Library | Category | Purpose |
| :--- | :--- | :--- |
| **Streamlit** | Web UI/Deployment | Used for rapid prototyping and hosting the final user interface. |
| **Sentence Transformers** | NLP/Embeddings | Converts paper abstracts and titles into high-dimensional vectors for similarity calculation. |
| **Pandas** | Data Processing | Handles dataset management, text cleaning, and storing embeddings in efficient file formats. |
| **Scikit-learn** | ML Utilities | Used for calculating **Cosine Similarity** between vectors to find the top N recommendations. |
| **Python** | Core Language | The primary language for the entire end-to-end logic and scripting. |

---

## 🧠 What I Learned and Skills Mastered

This project was a significant learning experience in productionizing ML models and orchestrating a robust NLP pipeline. Key demonstrated skills include:

### 1. NLP Data Engineering and Embeddings Mastery

* **Text Cleaning Pipeline:** Successfully implemented complex text pre-processing, stop word removal, and tokenization to ensure high-quality model input.
* **Pre-Calculation for Efficiency:** Mastered the technique of **persisting** all paper embeddings offline (e.g., in a `.pkl` file) to drastically reduce server load and optimize the performance of the `app.py` script by avoiding costly re-computation on every user interaction.

### 2. Full-Stack Integration and Deployment

* **UI/Model Separation:** Efficiently utilized **Streamlit's caching decorators** to ensure the heavy NLP model is loaded only once, preventing unnecessary re-running during user interaction.
* **Scalability Challenges:** Addressed the memory and CPU constraints inherent in deploying large NLP models and high-dimensional embedding files.
* **End-to-End Pipeline:** Successfully established the complete recommendation pipeline from raw data to the trained model, persisted embeddings, and the live web application.

---

## ⏭️ Future Enhancements

* Implementing **Collaborative Filtering** based on user interaction history.
* Building an API endpoint using **FastAPI** to enable programmatic access to the recommendation engine.
* Integrating the system with larger external sources like the **arXiv** API for real-time data updates.
