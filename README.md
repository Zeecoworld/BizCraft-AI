# BizCraft AI — Business Owner Toolkit

> Generate professional business proposals and competitor research reports in seconds — powered by Claude AI, runs entirely in your browser.

![BizCraft AI Preview](https://img.shields.io/badge/Powered%20by-Claude%20AI-gold?style=for-the-badge)
![No Install](https://img.shields.io/badge/No%20Install-Just%20Open%20%26%20Use-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## What Is This?

**BizCraft AI** is a free, open-source toolkit for business owners who want to work smarter — without hiring expensive consultants or spending hours writing documents from scratch.

It includes **two powerful AI tools** in a single file you open in your browser:

| Tool | What It Does |
|------|-------------|
| 📄 **Proposal Generator** | Fill in your client details → get a complete, professional business proposal ready to send |
| 🔍 **Competitor Research** | Enter your niche → get a structured competitive analysis with pricing, strategy & recommendations |

---

## Who Is This For?

- **Freelancers** tired of writing proposals from scratch
- **Consultants** who want polished client-facing documents fast
- **Small business owners** who don't have a marketing team
- **Startups** needing competitive intelligence without expensive tools
- **Anyone** who wants to look more professional without spending hours writing

---

## Requirements

Before you start, you need **one thing only**:

> **An Anthropic API Key** — this is what powers the AI.

### How to get your API key (takes 2 minutes):

1. Go to **[console.anthropic.com](https://console.anthropic.com)**
2. Sign up for a free account (or log in)
3. Click **"API Keys"** in the left sidebar
4. Click **"Create Key"** → copy the key (it starts with `sk-ant-`)
5. Keep it safe — you'll paste it into the tool

> **Cost:** The API is pay-as-you-go. Generating one proposal typically costs **less than $0.01**. Anthropic gives new users free credits to start.

---

## How to Use It (Non-Technical Users)

No coding, no installation. Just follow these steps:

### Step 1 — Download the tool

Click the green **"Code"** button on this GitHub page → **"Download ZIP"** → unzip the folder on your computer.

*Or:* Right-click [this link](./index.html) → "Save link as…" and save `index.html` anywhere on your computer.

### Step 2 — Open it in your browser

Find the `index.html` file you downloaded. **Double-click it** — it will open in Chrome, Safari, Firefox, or Edge. No internet connection needed to open it (only when generating content).

### Step 3 — Enter your API key

At the top of the page, paste your Anthropic API key into the box and click **"Save Key"**.

> Your key is **never sent to us** — it stays in your browser and goes directly to Anthropic's servers.

### Step 4 — Use the tools!

**To generate a proposal:**
1. Click the **"Proposal Generator"** tab
2. Fill in your business name, client name, what you're delivering, timeline, and price
3. Click **"Generate Proposal"**
4. In ~10 seconds, your full professional proposal appears
5. Click **"Copy"** or **"Download .txt"** to save it

**To run competitor research:**
1. Click the **"Competitor Research"** tab
2. Describe your business and target market
3. Add known competitors (optional) and choose your research focus
4. Click **"Generate Research Report"**
5. Get a full analysis with actionable recommendations

---

## How to Use It (Technical Users)

This is a pure client-side HTML/CSS/JS application — zero dependencies, zero build steps.

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/bizcraft-ai.git

# Open in browser (any of these work)
open index.html
start index.html      # Windows
xdg-open index.html   # Linux
```

Or serve it locally:

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .

# Then visit http://localhost:8080
```

### How it works under the hood

- **No backend.** The tool calls the [Anthropic Messages API](https://docs.anthropic.com/en/api/messages) directly from the browser using `fetch()`.
- **Streaming responses** via Server-Sent Events — text streams in word by word, just like Claude.ai.
- **No data stored.** The API key is held in a JavaScript variable only for the current session — it's never written to localStorage or sent anywhere except directly to `api.anthropic.com`.
- **Markdown rendering** is handled with a lightweight in-page regex parser — no external libraries.

### API call structure

```javascript
const response = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': YOUR_API_KEY,
    'anthropic-version': '2023-06-01',
    'anthropic-dangerous-direct-browser-access': 'true'
  },
  body: JSON.stringify({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 2000,
    stream: true,
    messages: [{ role: 'user', content: YOUR_PROMPT }]
  })
});
```

> The `anthropic-dangerous-direct-browser-access: true` header is required for browser-based API calls. This is safe for personal/local use but **do not deploy this publicly** without a backend proxy to protect your API key.

---

## 📁 File Structure

```
bizcraft-ai/
├── index.html        # The entire application (HTML + CSS + JS in one file)
├── README.md         # This file
├── LICENSE           # MIT License
└── CONTRIBUTING.md   # How to contribute
```

That's it. One file does everything.

---

## ⚠️ Important Notes

| ✅ Safe for | ⚠️ Not recommended for |
|-------------|------------------------|
| Personal use on your computer | Deploying publicly on a server with your key hardcoded |
| Sharing the HTML file with colleagues | Storing the API key anywhere permanent |
| Running locally via file:// or localhost | Committing your API key to Git |

**If you want to deploy this as a public web app**, you'll need a small backend proxy to keep the API key secret. Open an issue and we can help guide you.

---

## Customisation (For Developers)

Want to add more tools or change the prompts? Everything is in `index.html`.

**To change the proposal prompt**, find the `generateProposal()` function and edit the `prompt` variable.

**To add a new tool**, follow this pattern:

1. Add a new nav tab button in the `<header>`
2. Add a new `<div class="tool-panel">` in `<main>`
3. Add a `generate[ToolName]()` function in the `<script>` block that calls `callClaude(prompt, ...)`

**To change the AI model**, update the `model` field in the fetch body. Available models:
- `claude-sonnet-4-20250514` ← default (fast, smart, affordable)
- `claude-opus-4-20250514` ← more powerful, higher cost

---

## 🗺️ Roadmap

- [ ] Invoice & Quote Builder
- [ ] Business Email Drafter
- [ ] SOPs & Process Document Generator
- [ ] Job Description Writer
- [ ] Meeting Notes → Action Items converter
- [ ] Social Media Content Planner
- [ ] PDF export support

Have an idea? [Open an issue](../../issues/new) or submit a PR!

---

## Contributing

Contributions are very welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

Quick start:
1. Fork the repo
2. Make your changes to `index.html`
3. Test it locally
4. Open a pull request with a clear description

---

## 📜 License

MIT — free to use, modify, and share. See [LICENSE](./LICENSE) for details.

---

## 🙏 Credits

Built by [Isaac Yakubu](https://github.com/zeecoworld) by Zeecomedia.

Inspired by [frontend-slides](https://github.com/zarazhangrui/frontend-slides) — the idea that powerful tools don't need complex setups.

---

*Made for business owners who'd rather be running their business than fighting with software.*
