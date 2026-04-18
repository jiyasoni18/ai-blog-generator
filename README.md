# 📝 AI Blog Generator with Image

> A fully automated blog generation pipeline — from niche to publish-ready SEO blog post with AI-generated cover image, controlled entirely through Telegram.

---

## 🔄 Workflow

![Workflow](docs/workflow.png)

```
User sends niche via Telegram
         │
         ▼
Generate sub-niches (Gemini AI)
User selects one
         │
         ▼
Generate SEO keywords (Gemini + SERP API)
User selects keyword
         │
         ▼
Generate blog ideas + longtail keywords
         │
         ▼
Generate outlines + SEO headlines
         │
         ▼
User confirms → Generate full blog post
(with internal backlinks to previous blogs)
         │
    ┌────┴────────────┐
    ▼                 ▼
  Skip            Redo (regenerate
  blog            headline or outline)
    │                 │
    └────────┬────────┘
             ▼
   Generate AI cover image
             │
             ▼
   Save blog + image to cloud storage
             │
             ▼
   Send result to user via Telegram
             │
             ▼
   Has more blogs? → loop to next
   All done? → prompt next keyword
```

---

## ✨ Features

- 💬 **Telegram-controlled** — entire flow runs through chat, no UI needed
- 🧠 **Multi-agent AI pipeline** — separate Gemini agents for each stage: niches, keywords, ideas, outlines, full blog
- 🔍 **Real SEO data** — integrates SERP API to fetch live keyword data before generation
- 🖼️ **AI image generation** — auto-generates a matching cover image for every blog post
- 🔗 **Internal backlinking** — fetches previously generated blogs and adds relevant backlinks automatically
- 🔁 **Redo & skip** — regenerate just the headline or outline without restarting the whole flow
- ✅ **Session management** — each user has their own tracked session, multi-user ready
- 📂 **Auto cloud storage** — every blog post and image saved and organised automatically

---

## 🛠️ Tech Stack

`n8n` · `Google Gemini API` · `SERP API` · `Fal.ai (Flux Schnell)` · `Telegram Bot API`

---

## 👩‍💻 Author

**Jiya Soni**
📧 jiyasonii1803@gmail.com · [LinkedIn](https://www.linkedin.com/in/jiya-soni-5a1974292) · [GitHub](https://github.com/jiyasoni18)
