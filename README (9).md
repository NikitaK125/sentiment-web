# 🧠 SentimentIQ — Text Emotion Analyzer

A beautiful, minimal web tool that analyzes any text and detects whether it's **positive**, **negative**, **neutral**, or **mixed** — with word-level breakdown and analysis history!

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 🔗 Live Demo

> Host on GitHub Pages → `https://NikitaK125.github.io/sentiment-web`

---

## ✨ Features

- 🟢🔴🟡🟣 **4-way classification** — Positive / Negative / Neutral / Mixed
- 💥 **Intensifier detection** — "extremely good" scores higher than "good"
- 🔁 **Negation handling** — "not good" correctly detected as negative
- 😊 **Emoji detection** — recognizes 25+ sentiment emojis
- 🔍 **Word-level breakdown** — shows exactly which words drove the result
- 📊 **Confidence score** — percentage showing how strong the sentiment is
- 📋 **Analysis history** — see all texts analyzed this session
- ⚡ **4 example presets** — Positive, Negative, Mixed, Review
- ⌨️ **Ctrl+Enter** keyboard shortcut
- 📱 Fully responsive on mobile
- ✅ Zero external dependencies — pure HTML/CSS/JS!

---

## 🚀 How to Use

1. Download `index.html`
2. Open in any browser — works instantly!
3. Type or paste any text
4. Click **Analyze →** or press **Ctrl+Enter**

---

## 🎯 Example Use Cases

- Analyze **product reviews** before publishing
- Check the **tone of emails** before sending
- Analyze **customer feedback** quickly
- Check **social media posts** for tone
- Understand the **emotion behind messages**

---

## 🔬 How It Works

1. Text is **cleaned and tokenized** into words
2. Each word is checked against **positive/negative dictionaries**
3. **Intensifiers** (very, extremely) multiply the score
4. **Negations** (not, never) flip the sentiment
5. **Emojis** add to the score
6. Final percentage determines **Positive / Negative / Neutral / Mixed**

---

## 🌍 Host for Free on GitHub Pages

1. Create a repo named `sentiment-web`
2. Upload `index.html`
3. Go to **Settings → Pages → Source → main branch**
4. Live at: `https://NikitaK125.github.io/sentiment-web` 🎉

---

## 📁 Project Structure

```
sentiment-web/
├── index.html    # Entire app in one file!
├── LICENSE
└── README.md
```

---

## 🌱 Future Improvements

- [ ] Connect to Claude or OpenAI API for deeper analysis
- [ ] Export results as CSV or PDF
- [ ] Chart showing sentiment trend across multiple texts
- [ ] Support for multiple languages

---

## 📄 License

MIT License — free to use and customize!

---

## 🙋‍♂️ Author

Made by **Nikita Kalbande** — [github.com/NikitaK125](https://github.com/NikitaK125)
