# 🧠 FactForge AI — Wiki Home  

**FactForge AI** is a Chrome extension for **AI‑assisted fact‑checking** with optional real‑time web research.  
It synthesizes evidence, assigns a **Truth Score**, and presents annotated sources with **credibility signals** — helping you evaluate claims *quickly and transparently*.  

---

### ⚠️ Important Disclaimer (Read First)
- You are responsible for verifying outputs. AI systems can sometimes be wrong, incomplete, outdated, or misleading.  
- The developer accepts **no liability** for mistakes, omissions, or outcomes from using this extension.  
- Results are for **information only** (not legal, medical, or financial advice). Always check original/primary sources.  
- This extension is for **AI‑assisted fact‑checking** which means that the AI ASSISTS YOU to make the final decision about whether the claim is true or not and to what extent. This helps with the development of critical thinking and the avoidance of an absolute "True or False" rationale that may lead to partisan bipolar way of thinking. Always check original/primary sources.  
---

### 🌍 Quick Links
- **Chrome Web Store**: *(link to your listing)*  
- **📸 Screenshots**: Add to this wiki page or the Store listing  

---

### ✨ Highlights
- **Multi‑Provider AI:** GitHub Models, OpenRouter, OpenAI, Groq, GLHF, Chutes (Claude) + optional Hugging Face models  
- **Research Pipeline:**  
  - 📝 Knowledge check for expectations  
  - 🔍 Smart query generation (translates to concise English when needed)  
  - 🌐 DuckDuckGo search (JSON API + HTML fallback)  
  - 📊 Source relevance scoring with fact‑check prioritization  
  - 🧾 Evidence synthesis + consensus → Truth Score  
- **Source Credibility UI:**  
  - 🎖 Badges: Recent | Fact‑Check | Relevance Score  
  - 📰 MBFC integration with bias/factual ratings  
- **Flexible UI:** In‑Page Overlay + Side Panel ✨  
- **📑 Reports & Sharing:** One‑click **copy, save, or export** (.txt)  

---

### 🛠 Install
1. Install from the **Chrome Web Store**  
2. (Optional) Pin FactForge AI to your toolbar  

---

### ⚙️ Setup
1. Open the extension → Settings (Options)  
2. Add an **API key** from: GitHub Models | OpenRouter | OpenAI | Groq | GLHF | Chutes (Claude)  
3. Hit **“Test Connection”** to verify ✅  
4. Save settings  

💡 *Remember: Some providers require billing. You are responsible for usage costs and following provider terms.*  

---

### 🚀 Using FactForge AI
- **From Popup:**  
  - Pick *Provider + Model*  
  - Choose depth: Quick ⚡ | Standard 📊 | Detailed 🔎  
  - Paste a claim (≤2000 chars) → Click **Analyze**  
- **From Web Page:**  
  - Select text → Right‑click → “FactForge AI: Fact‑Check This”  
- **Overlay Features:**  
  - Shows **Truth Score + Confidence Badge**  
  - Statement, Summary, Supporting vs Contradicting Evidence  
  - Credibility Badges + MBFC ratings  
  - Actions: Copy 📋 Share 🔗 Save Report 📄  

---

### 📜 How It Works (High‑Level)
1. Normalize claim (translate if needed)  
2. Generate compact queries  
3. Search via DuckDuckGo (JSON + fallback)  
4. Rank sources (fact‑check priority)  
5. Run AI analysis → structured JSON evidence  
6. Calibrate Truth Score  
7. Render **structured fact‑check report**  

---

### 🔌 Providers & Models
- **Supported APIs**: GitHub Models, OpenRouter, OpenAI, Groq, GLHF, Chutes (Claude), Hugging Face  
- Auto fetch model lists where possible, otherwise defaults provided  
- Supports manual custom model IDs  

---

### 🔑 Permissions (Why They’re Needed)
- **storage:** Keys, settings, and local history  
- **activeTab, scripting, tabs:** Overlay injection  
- **contextMenus:** Right‑click menu  
- **sidePanel:** Side Panel UI  
- **downloads:** Export reports  
- **host_permissions:** Fetch credibility data (e.g., Reuters, AP, Snopes, PolitiFact, FactCheck.org, MBFC metadata)  
- **AI endpoints:** Contact AI providers (OpenAI, Groq, etc.)  

---

### 🔒 Privacy & Data Handling
- API keys → stored in Chrome sync only (not sent to third parties)  
- History & stats → stored locally (clearable anytime)  
- Your queries go only to: chosen AI provider + DuckDuckGo  
- No telemetry, no analytics 🚫📊  

---

### 📤 Export & Sharing
- Save comprehensive **.txt report** (statement, score, evidence, methodology)  
- One‑click **Copy/Share** text for messaging or notes  

---

### 🛠 Troubleshooting
- **Missing API key** → Enter a valid one in Settings  
- **Model list fails** → Use known IDs or retry  
- **Overlay not showing** → Some pages block scripts (e.g., Chrome://). Try History  
- **Text too long** → ≤2000 chars  
- **401/403/429 errors** → Check plan/limits; try another provider/model  

---

### ⚡ Known Limitations
- Not a definitive fact checker ❌  
- Web data + AI → may produce wrong or incomplete results  
- Domain restrictions affect content extraction  
- Search quality varies → may return “insufficient_data”  

---

### ❓ FAQ
- **Is it free?** Yes, extension is free. Providers may charge for API usage.  
- **Do you store my API keys?** No. Stored locally in Chrome sync only.  
- **Can I analyze local files?** Enable **“Allow file URLs”** in Chrome extension settings.  
- **Does it work offline?** No. Requires internet.  

---

### 🆕 Changelog (v2.0)
- Multi‑provider model pipeline 🔌  
- Real‑time DDG research 🌐  
- Truth Score calibration 🎯  
- MBFC integration 📰  
- Overlay + Side Panel UX  
- Export reports + one‑click sharing  
- Cleaner error handling  

---

### ⚖️ Legal & Responsibility
- Informational purposes only  
- No warranties / No liability  
- Users are 100% responsible for verifying results and consequences  
- Respect **laws, provider terms, and third‑party rights**  

By using **FactForge AI**, you agree to these terms ✅  
