# Smart Notes (Local AI Notes App)

Hi! This project is a small but meaningful attempt to build a local, privacy-first note-taking system with AI features. It is inspired by the Smart Notes idea from AOSSIE for GSoC.

Instead of relying on cloud services, everything here runs locally on your machine. The idea is simple — your notes are yours, and the intelligence around them should also stay with you.

---

## 🌱 What this project does

This app lets you:

* Write and store notes
* Ask questions based on your notes
* Get short summaries of your notes
* See related notes automatically

All of this is powered by a basic Retrieval-Augmented Generation (RAG) pipeline running locally.

---

## 🧠 Features

### 1. Ask Questions (Q&A)

You can ask questions about your notes, and the system will try to answer using only the content you’ve written.

### 2. Smart Summarization

Notes can be summarized into a short, clean sentence instead of just repeating the same text.

### 3. Related Notes

When you add a new note, the system suggests other notes that are similar in meaning.

### 4. Local First

Everything runs on your system — no mandatory APIs, no cloud dependency.

### 5. Desktop App

The app is wrapped using Electron so it can run like a desktop application.

---

## ⚙️ Tech Stack

* Python (Flask)
* HTML + CSS (simple UI)
* HuggingFace Transformers
* Sentence Transformers (for embeddings)
* Electron (for desktop wrapper)

---

## 🏗️ How it works (simple view)

1. Notes are stored locally
2. Each note is converted into embeddings
3. When you ask a question:

   * relevant notes are retrieved
   * a model generates an answer from that context

---

## 🚀 How to run the project

### 1. Clone the repo

```
git clone https://github.com/KRISHNPRIY2820/smart-notes-mvp.git
cd smart-notes
```

### 2. Create virtual environment

```
python -m venv venv
venv\Scripts\activate
```

### 3. Install requirements

```
pip install -r requirements.txt
```

### 4. Run the backend

```
python app.py
```

Open in browser:

```
http://127.0.0.1:5000
```

---

## 💻 Run as Desktop App (Electron)

```
cd frontend
npm install
npm start
```

---

## 🧪 Current limitations

* UI is basic (focused more on functionality)
* Models are simple and not heavily optimized
* No persistent vector database yet

---

<<<<<<< HEAD


- Main Interface  
- Adding Notes
<img width="2362" height="924" alt="Screenshot 2026-03-30 034044" src="https://github.com/user-attachments/assets/b3d84f48-dab9-4472-b8d7-d7c6a723ab06" />

- Asking Questions
  <img width="2367" height="800" alt="Screenshot 2026-03-30 034107" src="https://github.com/user-attachments/assets/5cb144db-c2fb-4bc3-ad71-e6ef6bab753e" />

- Summary Output  
<img width="2373" height="660" alt="image" src="https://github.com/user-attachments/assets/7cccf1f1-d15b-4176-8385-911276747830" />
<img width="2360" height="911" alt="image" src="https://github.com/user-attachments/assets/7ecc03ab-50e1-474a-a132-89c2a2a24489" />


=======
>>>>>>> 637208f (MODIFIED THE WHY THIS PROJECT)
## 🌟 Why this project

Most note-taking tools today depend heavily on the cloud. This project explores a different direction — keeping everything local while still providing AI assistance.
>This MVP focuses on building a strong local-first foundation, with scalability planned in future iterations.

This project is not just about adding AI features to notes, but about helping users interact with their own knowledge more meaningfully.

Instead of treating notes as static text, the goal is to make them searchable, connected, and understandable through context.

The focus is on building a system that understands relationships between notes, rather than just storing them.
---
## 🌍 Example Use Cases

- A student revising multiple subjects can quickly find connections between topics  
- A researcher can link related ideas across different notes  
- A user can ask questions like “What did I learn about neural networks?” and get contextual answers  
## 🚧 Future Improvements

- Multi-page UI instead of a single screen for better feature separation
- Persistent storage so notes are saved locally and do not vanish after restarting the app
- Knowledge graph visualization to explore connections between notes
- Improved retrieval using hybrid search (keyword + semantic)
- Enhanced UI using React + Electron
- Optional multi-device sync while maintaining privacy

---

## 🤝 Contribution

This is part of my GSoC preparation with AOSSIE. Any feedback or suggestions are genuinely welcome.

---

## 📜 License

GNU GPL v3

---

Thanks for checking this out 🙂
