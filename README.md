# The Art of Paraphrasing · FINGERPRINT C1

**One meaning. More than one sentence.**
A bilingual (English / Persian) self-study lesson for **C1** learners on **paraphrasing**: changing the form of a sentence while keeping its meaning. Every English sentence in the lesson can be played as audio.

### ▶ Live site: **https://englishwithmohy.github.io/Paraphrasing/**

📄 **Printable PDF:** use **Download PDF** at the top of the site, or [download it here](The_Art_of_Paraphrasing_audio.pdf). This A4 version has a small speaker icon next to every English sentence that links to its audio file.

---

## What's inside

The lesson follows the printed *LINGUAPRINT / FINGERPRINT C1* booklet, section by section:

| # | Section | Focus |
|---|---------|-------|
| 01 | The Core Idea | Keep facts, degree, time, negation and logic, and change only the form |
| 02 | Change the Viewpoint | Active ↔ passive |
| 03 | Verb ↔ Noun | Nominalisation without adding claims |
| 04 | Cause & Contrast | Preserving logical relationships (*although / despite / because of*) |
| 05 | Meaning Lab | Faithful, meaning changed, or information missing? |
| 06 | Independent Reuse Lab | Two rounds of independent rewriting |
| 07 | Transfer Test | The skill applied to new situations |
| 08 | Answer Key | Model answers and self-assessment |
| 09 | Bilingual Glossary | English, IPA and Persian meaning |
| 10 | Your English | Checklist and next steps |

## Features

- 🔊 **Audio for every English sentence.** Headings, explanations, examples, exercises, answers, glossary words and the checklist each have a round play button.
- 🗣️ **Three voices**
  - a **narrator** for headings, explanations and instructions;
  - a **second female voice** for example and exercise sentences with a female or neutral subject;
  - a **male voice** for sentences about male characters (*Brian, Mikey, he*).
- ⏯️ **Simple controls:** pause / resume, stop (or press **Esc**), and speed **0.75× / 1× / 1.25×**. The speed you choose is remembered.
- ✨ The sentence that is playing is **highlighted**, and a clear message appears if an audio file is missing or cannot be played.
- 📱 **Responsive.** Works on phones, tablets and desktops.
- 🔤 **Proper Persian typography:** right-to-left text with the Vazirmatn font and correct half-spaces.
- 📴 **Works offline after download.** Choose **Code → Download ZIP**, unzip, and double-click `index.html`. No internet, server or installation is needed.
- 🧩 **No frameworks and no build step.** The site is plain HTML, CSS and a little JavaScript.

## Folder structure

```
.
├── index.html        the whole lesson + the audio player (inline JavaScript)
├── styles.css        layout and booklet styling (desktop and phone)
├── audio/            157 MP3 files, 001.mp3 … 157.mp3, in reading order
│                     (a sentence that appears several times shares one file)
├── fonts/            DejaVu Sans (English) and Vazirmatn (Persian) + their licence files
├── The_Art_of_Paraphrasing_audio.pdf   printable A4 version with audio links
├── robots.txt        asks search engines not to crawl (the page also has a noindex tag)
├── _config.yml       keeps README.md off the published site
└── README.md         this file
```

## About the audio (AI-generated voices)

All audio in this lesson was **generated with AI text-to-speech by [ElevenLabs](https://elevenlabs.io)** (model *eleven_multilingual_v2*), using three of its stock voices. The voices are synthetic. They are not recordings of real speakers. Pronunciation is generally natural American English, but like any synthetic speech it may occasionally differ from a human reading.

The site itself plays these pre-made MP3 files. It does **not** use the browser's text-to-speech.

## Fonts and licences

| Font | Used for | Licence |
|------|----------|---------|
| **DejaVu Sans** (Regular, Bold) | English text | Bitstream Vera Fonts licence; DejaVu changes are in the public domain. See [`fonts/DejaVu-LICENSE.txt`](fonts/DejaVu-LICENSE.txt) |
| **Vazirmatn** (Regular, Bold), © The Vazirmatn Project Authors | Persian text | SIL Open Font License 1.1. See [`fonts/Vazirmatn-OFL.txt`](fonts/Vazirmatn-OFL.txt) |

Many thanks to the DejaVu and Vazirmatn projects.

## Updating the site

GitHub Pages publishes the `main` branch (root folder). Every push updates the live site within about a minute.

1. **Change text:** edit `index.html`. Keep each playable English sentence inside
   `<span class="speak" data-audio="audio/NNN.mp3">…</span>`. The play button is added automatically.
   Removing the `speak` class removes the button.
2. **Change or add audio:** put the MP3 in `audio/` with a three-digit name, for example `audio/158.mp3`, and point the
   sentence's `data-audio` at it. Keep the same voice and settings so the lesson sounds consistent.
3. **Check locally:** double-click `index.html` and click a few play buttons.
4. **Publish:**
   ```bash
   git add index.html styles.css audio/
   git commit -m "Update lesson"
   git push
   ```

> Never commit API keys or `.env` files. This repository contains only the public website.

---

## فارسی

**هنر بازنویسی (Paraphrasing): یک مفهوم، چند ساختار**

این درس خودآموز دوزبانه (انگلیسی و فارسی) برای زبان‌آموزان **سطح C1** است. در آن یاد می‌گیرید یک جمله را با ساختار دیگری بازنویسی کنید، بی‌آنکه معنا، زمان، میزان قطعیت یا رابطهٔ منطقی آن تغییر کند.

- **سایت:** https://englishwithmohy.github.io/Paraphrasing/
- **نسخهٔ PDF:** با دکمهٔ **Download PDF** در بالای سایت، نسخهٔ چاپی A4 را دانلود کنید. کنار هر جملهٔ انگلیسی یک آیکون بلندگو هست که به فایل صوتی همان جمله لینک شده است.
- **صدا برای همهٔ جمله‌های انگلیسی** با سه صدا: راوی، صدای زن دوم و صدای مرد. سرعت پخش را می‌توانید روی ۰٫۷۵، ۱ یا ۱٫۲۵ بگذارید.
- **روی گوشی و کامپیوتر** درست نمایش داده می‌شود.
- **استفادهٔ آفلاین:** از دکمهٔ Code گزینهٔ Download ZIP را بزنید، فایل را باز کنید و روی `index.html` دوبار کلیک کنید.
- **شفاف‌سازی:** همهٔ صداها با هوش مصنوعی و سرویس ElevenLabs ساخته شده‌اند و صدای گویندهٔ واقعی نیستند.
- **فونت‌ها:** Vazirmatn برای فارسی (مجوز SIL OFL 1.1) و DejaVu Sans برای انگلیسی (مجوز آزاد Bitstream Vera / DejaVu).
