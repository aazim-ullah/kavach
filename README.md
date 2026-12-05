# Kavach (कवच) — Digital Arrest & Police/CBI Call Panic Breaker

**Kavach** is a calming, high-contrast, zero-build single-page web application built to protect parents, elderly citizens, and non-tech-savvy users from India's most urgent cyber scams: **"Digital Arrest" video calls, fake CBI/Police/ED threats, fake TRAI SIM deactivation calls, and Bank KYC phishing.**

Powered by **Google Gemini (`gemini-2.5-flash`)** with an instant built-in **Demo Mode (No API Key Needed)** so anyone can test and use it immediately.

---

## The Problem

Scammers impersonating Police, CBI, Customs, RBI, or TRAI officers trap victims on WhatsApp/Skype video calls using:
- **Fake Authority:** Police uniforms, forged FIRs, and counterfeit arrest warrants.
- **Isolation Tactics:** Ordering victims not to hang up or speak to family members.
- **Artificial Urgency:** Threatening immediate arrest unless money is transferred to a "verification account."

When a parent or senior citizen is terrified on a live call, complex cybersecurity apps fail. They need **instant reassurance, clear Indian legal facts, a voice reading guidance aloud, and exact words to hang up safely.**

---

## Key Features

1. **1-Tap Panic Mode ("I'm on a Police/CBI Video Call Right Now")**
   - Immediately opens a calm breathing & grounding banner.
   - Displays **3 unbreakable Indian legal facts** (Indian Police, CBI, ED, Customs, and TRAI never arrest or interrogate over WhatsApp/Skype video calls, never ask for money transfers to clear your name, and use isolation as a scam tactic).
   - Includes instant **Read Reassurance Aloud** (`en-IN` / `hi-IN`), a **Safe Exit Script**, and **WhatsApp Family Alert**.

2. **English / हिंदी (Hindi) Toggle + Voice Readout**
   - Switch between **EN** and **हिंदी** in the header to read the interface, Panic Mode legal facts, and exit script in Hindi, with matching `hi-IN` speech synthesis.

3. **Multimodal Scam Analyzer (Text + Screenshot Upload)**
   - Paste what the caller is saying, an SMS/WhatsApp message, or upload a fake CBI/FIR/warrant screenshot (`PNG`, `JPG`, `WEBP`).
   - Uses **Gemini 2.5 Flash** (`gemini-2.5-flash`) when a Gemini API key is provided in the browser session, or runs the built-in calibrated **Demo Mode** covering Digital Arrest, Bank KYC/AnyDesk/APK, TRAI SIM, Electricity Disconnection, Lottery/Refund, and AI Voice-Clone Family Emergency scams while accurately passing normal everyday messages as safe (`LOW` risk).

4. **One-Click Sample Presets (3 Scams + Safe Message Test)**
   - **Sample 1:** Fake CBI Narcotics Parcel "Digital Arrest" threat.
   - **Sample 2:** Fake Bank KYC / Account Freeze threat.
   - **Sample 3:** Fake TRAI SIM Deactivation call.
   - **Test a Safe Message:** Verifies that benign family/daily messages are not falsely flagged.

5. **Elderly-Friendly Actionable Output**
   - **Scam Risk Meter & Evidence Chips** showing the risk percentage and exact signals detected.
   - **Manipulation Tactics Detected** (e.g., *Isolation Tactic*, *Fake Authority & Uniform*, *Artificial Urgency*).
   - **Read Aloud Button** via browser `speechSynthesis` (`en-IN` / `hi-IN`).
   - **1-Tap Safe Exit Script** with a copy button — exact calm words to say before hanging up.
   - **Saved Family WhatsApp SOS Number & 1-Tap Dial 1930:** Save a trusted relative's mobile number locally in **Settings / Key** so WhatsApp opens their chat directly, or tap **Dial 1930** (`tel:1930`) / `cybercrime.gov.in`.

---

## Tech Stack

- **Frontend:** HTML5 + Tailwind CSS (CDN) + Vanilla JavaScript (Zero build step, single `index.html`)
- **AI Engine:** Google Gemini API (`gemini-2.5-flash` via REST `generateContent`) + Built-in Demo Mode fallback
- **Accessibility:** Browser `window.speechSynthesis` (`en-IN`), large high-contrast typography, keyboard focus rings
- **Deployment:** Instant static hosting on Vercel or GitHub Pages

---

## Quick Start (Zero Build Step)

### Run Locally
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (Chrome, Safari, Edge, Firefox), or serve with:
   ```bash
   npx serve .
   ```
3. **Demo Mode** works immediately with no API key.
4. *(Optional)* Click **Gemini Key** in the top header and paste a free key from [Google AI Studio](https://aistudio.google.com/apikey) to run live multimodal analysis with `gemini-2.5-flash`. Keys are stored in browser `sessionStorage` only.

### Deploy to Vercel or GitHub Pages
- **Vercel:** Import the GitHub repository and deploy with default settings (Framework Preset: `Other`, Output Directory: `.`).
- **GitHub Pages:** Go to **Settings → Pages → Deploy from a branch (`main` / `/root`)**.

---

## Disclaimer

Kavach provides educational scam-awareness guidance and rapid panic-breaking support. In an emergency or if money has already been transferred, immediately call India's National Cyber Crime Helpline at **1930** or report at [cybercrime.gov.in](https://cybercrime.gov.in).
