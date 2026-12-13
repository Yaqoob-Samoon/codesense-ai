# CodeSense AI

A code reviewer that runs entirely in the browser. Paste code, pick a tab, and Google Gemini returns a review. There is no backend and nothing to install.

**Try it:** https://yaqoob-samoon.github.io/codesense-ai/ (you'll need a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey); it's stored only in your browser)

![CodeSense AI editor with sample code](docs/screenshot.png)

## Features

- **Bug Hunter:** logic errors, off-by-one mistakes and unhandled exceptions
- **Security Scan:** OWASP-style checks such as SQL injection, XSS and hardcoded secrets
- **Code Quality:** a score out of 100 with a breakdown
- **Architecture:** a Mermaid flowchart generated from the code
- **Optimize:** suggested changes shown as a diff
- **Team guidelines:** write your own rules and they are added to each review prompt (except Architecture)
- **History:** past reviews are kept in the browser

## Tech stack

HTML, CSS and vanilla JavaScript · Gemini API (`gemini-2.5-flash`) · highlight.js · marked · DOMPurify · Mermaid

## Run it

```bash
git clone https://github.com/Yaqoob-Samoon/codesense-ai.git
cd codesense-ai
```

Open `index.html` in a browser, then paste a free API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

## Good to know

- Your API key and review history are stored in `localStorage`. Don't use the app on a shared computer.
- The code you review is sent to Google's Gemini API. Don't paste confidential code.
- The "AI / Copy Suspicion" bar is a simple count of generic variable names, not a real plagiarism check.

## Author

**Yaqoob Samoon** · [GitHub](https://github.com/Yaqoob-Samoon) · [LinkedIn](https://www.linkedin.com/in/yaqoob-samoon-2a981a265/)
