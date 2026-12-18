# 🤖 Offline GenAI Chatbot – AI Teaching Assistant

## 📌 Project Overview

This project is an Offline Generative AI Chatbot developed using the **SmolLM2-360M-Instruct** pretrained language model from Hugging Face.

The chatbot works as an AI Teaching Assistant that answers user questions and explains concepts in simple English with examples.

It uses Python, PyTorch, and Hugging Face Transformers to generate responses locally on a CPU.

## 🎯 Project Objectives

- Build an AI-powered teaching assistant.
- Generate answers using a pretrained language model.
- Explain technical concepts in simple English.
- Maintain conversation history.
- Run the chatbot locally without requiring an internet connection after downloading the model.

## 🛠️ Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- SmolLM2-360M-Instruct
- Jupyter Notebook

## ⚙️ Features

- AI-powered question answering.
- Simple English explanations.
- Context-aware conversation using chat history.
- Local model loading.
- CPU-based execution.
- `/reset` command to clear conversation history.
- `/exit` command to stop the chatbot.

## 📂 Project Structure

```text
AI-Teaching-Assistant/
│
├── AI_Project.ipynb
├── README.md
└── requirements.txt
```

## 📥 Installation and Setup

**Step 1: Clone the repository**

```bash
git clone https://github.com/Sakshi-Terdale/AI-Teaching-Assistant.git
```

**Step 2: Navigate to the project folder**

```bash
cd AI-Teaching-Assistant
```

**Step 3: Install dependencies**

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install transformers
```

**Step 4: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Run the notebook**

Open `AI_Project.ipynb` and execute the cells sequentially.

The pretrained model is downloaded from Hugging Face during the initial setup and saved locally.

## 🧠 Model Information

- Model Name: SmolLM2-360M-Instruct
- Model Source: Hugging Face
- Model Type: Instruction-tuned Language Model
- Execution: Local CPU

## 💡 Example Use Cases

- Learning Generative AI concepts.
- Understanding Machine Learning.
- Getting simple explanations of technical topics.
- Asking educational questions.

## 🚀 Future Improvements

- Develop a web-based chatbot interface.
- Add voice input and output.
- Improve conversation memory.
- Add support for multiple languages.

## 👩‍💻 Author

**Sakshi Terdale**

GitHub: https://github.com/Sakshi-Terdale

---

⭐ If you find this project useful, feel free to explore and learn from it!

