# EVO

Tools for the Evo member support team. Live at **https://grigorreverie.github.io/EVO/**

| Project | Folder | Link |
|---|---|---|
| EVO P2A (live) | `EVO-P2A/` | https://grigorreverie.github.io/EVO/EVO-P2A/ |
| EVO P2A Preview | `EVO-P2A-Preview/` | https://grigorreverie.github.io/EVO/EVO-P2A-Preview/ |
| EVO SOP Builder (stand-alone) | `EVO-SOP-Builder/` | https://grigorreverie.github.io/EVO/EVO-SOP-Builder/ |
| P2A Demo Hub | `EVO-Demo/` | https://grigorreverie.github.io/EVO/EVO-Demo/ |
| P2A Agent card | `EVO-Agent-Card/` | https://grigorreverie.github.io/EVO/EVO-Agent-Card/ |
| P2A Cards (test) | `EVO-P2A-Cards/` | https://grigorreverie.github.io/EVO/EVO-P2A-Cards/ |
| P2A Cards SOP Builder (test) | `EVO-Cards-SOP-Builder/` | https://grigorreverie.github.io/EVO/EVO-Cards-SOP-Builder/ |
| P2A Assets Tracker (test) | `EVO-Assets-Tracker/` | https://grigorreverie.github.io/EVO/EVO-Assets-Tracker/ |

## EVO P2A
- **Sign in first.** Agents sign in with the name and password the admin gave them (Settings → Agents). The admin uses **Admin sign in** with a GitHub token that can write to the private `EVO-admin` repo.
- **Rules first, AI on demand.** Problem2Action matches the SOP from **trigger words**, name, tags and "When to use"; fills the reply and ticket templates from details found in the email; and lists the SOP's **info needed**, links and to-dos. AI runs only when someone presses **✨ Ask AI**. Set trigger words and info needed in each SOP under **Matching (no AI)**, or use **Fill matching data** in SOPs.
- **AI runs inside the app.** Gemini is the default (free tier). Agents can connect ChatGPT or Claude with their own key; the admin can share a team key through the update file. The app picks a current model automatically.
- **Library.** The admin keeps the master in the private `EVO-admin` repo and pushes updates from the app (Settings → Library & updates). Each push also saves a dated copy in `Library Version History`.
- **Vault.** Each push saves the latest library, encrypted, as `EVO-P2A/vault.json`. Agents tap **Get latest from the Vault**; their sign-in password unlocks it. Nobody else can read it.

## Files in this repo
- `EVO-P2A/index.html`: the app (built from the claude.ai version; no SOP content or internal links).
- `EVO-P2A/version.json`: which library update is newest. Written by the admin's **Push update** button.
- `EVO-P2A/vault.json`: the latest library, encrypted. Written by **Push update**.
- `EVO-P2A/agents.json`: the sign-in list. Only scrambled values; no names or passwords. Written by **Publish sign-in list**.
- `EVO-P2A-Preview/index.html`: the next version (P2A 2.13), for trying out before it goes live. It has no data files of its own: it reads the sign-in list, Vault and library version from `EVO-P2A/`, so agents sign in the same way and see the same SOPs.
- `EVO-P2A-Rules/index.html`: forwards old links to `EVO-P2A/`.
- `EVO-SOP-Builder/index.html`: a separate page for building one SOP and downloading it as a `.md` file P2A imports. One file, no data, no sign-in; the work stays in the person's browser. The example in it is made up. This is a backup copy of the builder on claude.ai.

Don't edit `version.json` or `agents.json` by hand; the app manages them.

## Learning from agent logs (no AI at use time)

- Agents can save messages (personal details removed) from P2A with ＋ Log and send the file to the admin.
- The admin accepts them in Architecture, then uses **Find patterns** (no AI) or **Learn with AI** (one request) to turn them into trigger words, details to pull out, draft SOPs and templates, each with 3 options.
- SOPs can define **details to pull out** (trip number, order id) with a pattern; they fill placeholders in replies and ticket notes.
- When nothing matches, agents get a general checklist and a warm general reply. Ticket notes can be Markdown. Agents can add a personal line to replies.
