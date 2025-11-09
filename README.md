# 🌍 Lingua Franca Translate

**Lingua Franca** is a sleek and rapid multilingual translator web application, developed with **Flask**, **JavaScript**, and an unofficial, free **Google Translate API**.  
It offers seamless translation between dozens of languages, featuring instant text-to-speech and a modern user interface.

---

## 🔧 Overview

Designed during academic training, this project demonstrates how to integrate third-party APIs into a responsive web application using **Flask** for backend processing.

**Key user features:**
- Translate text between multiple languages
- Instantly swap source and target language
- Listen to translated text with browser-powered text-to-speech
- Intuitive, responsive design built with **HTML**, **CSS**, and **JavaScript**

---

## 🔁 How It Works

1. User inputs text and selects languages.
2. The frontend sends a translation request to the Flask backend.
3. Flask relays this to the unofficial **Google Translate API** and awaits a response.
4. The API returns the translation.
5. Flask serves the result back to the frontend.
6. The user can activate text-to-speech for the translated text.

---

## 🧠 Technologies Used

- **Python**
- **Flask** — Lightweight backend web framework for handling requests and routing
- **Google Translate API** — Unofficial, free endpoint powering the translations
- **HTML / CSS / JavaScript** — Responsive and interactive UI/UX

> ⚠️ **Note:** As this app relies on an unofficial endpoint, service reliability depends on Google's policies and may change.

---

## 📂 Project Structure
lingua-franca/ </br>
├── app.py </br>
├── requirements.txt </br>
├── .gitignore </br>
├── static/ </br>
│ ├── style.css </br>
│ ├── script.js </br>
│ └── logo.jpg </br>
├── templates/ </br>
│ └── index.html
