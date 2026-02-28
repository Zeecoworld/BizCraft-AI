# Contributing to BizCraft AI

Thank you for your interest in contributing! This is a community-driven project built for business owners, and every improvement matters.

## 🧭 Ways to Contribute

### Non-Technical Contributions
- **Test the tools** and report bugs or confusing UX via [GitHub Issues](../../issues/new)
- **Suggest new tools** — what would save you the most time as a business owner?
- **Improve prompts** — if you find a prompt produces better output, share it in Discussions
- **Share feedback** — star the repo if it helped you, and tell others about it

### Technical Contributions
- Fix bugs
- Add new tool panels
- Improve the UI/design
- Add PDF export functionality
- Improve the markdown renderer
- Add i18n / language support

---

## 🛠️ Development Setup

```bash
git clone https://github.com/YOUR_USERNAME/bizcraft-ai.git
cd bizcraft-ai
open index.html  # That's literally it
```

No npm, no build step, no framework. Edit `index.html` and refresh your browser.

---

## 📐 Adding a New Tool

Follow this pattern to add a new tool panel:

### 1. Add a nav tab (in `<header>`)

```html
<button class="nav-tab" onclick="switchTool('mytool')">🛠 My New Tool</button>
```

### 2. Add the panel (in `<main>`)

```html
<div class="tool-panel" id="panel-mytool">
  <div class="tool-header">
    <div class="tool-label">Tool 03</div>
    <h2>My New Tool</h2>
    <p>Short description of what this tool does.</p>
  </div>

  <div class="form-grid">
    <!-- Your form fields here -->
    <div class="field">
      <label>Input Label</label>
      <input type="text" id="mt-input" placeholder="e.g. example" />
    </div>
  </div>

  <button class="btn-generate" onclick="generateMyTool()">
    <span>✦</span> Generate
  </button>

  <div class="error-msg" id="mytool-error"></div>

  <div class="output-wrap" id="mytool-output">
    <div class="output-toolbar">
      <span class="output-title">🛠 Output</span>
      <div style="display:flex;gap:0.5rem;">
        <button class="btn-download" onclick="copyOutput('mytool-body')">📋 Copy</button>
        <button class="btn-download" onclick="downloadTxt('mytool-body', 'my-tool')">⬇ Download</button>
      </div>
    </div>
    <div class="loader" id="mytool-loader"><div class="spinner"></div><div>Generating…</div></div>
    <div class="output-body formatted" id="mytool-body"></div>
  </div>
</div>
```

### 3. Add the generate function (in `<script>`)

```javascript
async function generateMyTool() {
  const input = document.getElementById('mt-input').value.trim();

  const prompt = `Your prompt here. Use the input: ${input}`;

  await callClaude(prompt, 'mytool-body', 'mytool-loader', 'mytool-output', 'mytool-error');
}
```

That's it!

---

## 📝 Pull Request Guidelines

1. **One feature per PR** — keep PRs focused and easy to review
2. **Test locally** before submitting
3. **Describe your change** — what does it do, why is it useful?
4. **Follow the existing code style** — no external dependencies, keep it in one file

---

## 🐛 Reporting Bugs

Open an issue with:
- What you were trying to do
- What happened instead
- Your browser and OS
- Any error messages (open browser DevTools → Console)

---

## 💬 Questions?

Open a [GitHub Discussion](../../discussions) — no question is too basic.
