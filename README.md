\# 🌐 SKIMR — Free AI Browser Agent



Skims every open tab in your browser and turns them into a structured report — filter by deadlines, prices, jobs, news, or specific sites.



\*\*100% free, zero signup.\*\* No OpenAI key, no OpenRouter, no account anywhere. OpenCode ships with free-tier models built in (MiMo V2.5 Free is one of them) — install it and the model is already there.



```

$ @browser-skimmer skim for deadlines



📌 12 tabs scanned · 3 deadlines found



1\. Codefusion 2K26 — registration closes July 4

&#x20;  https://codefusion2k26.dev

2\. UNSW Foundation Studies — intake deadline Aug 15

&#x20;  https://unsw.edu.au/...

3\. Freelance invoice #042 — due June 30

&#x20;  https://notion.so/...

```

\*(sample output — yours will reflect whatever's actually open)\*



\---



\## 🧠 How it works



OpenCode (the agent runtime) drives a free model, which talks to your browser over Chrome DevTools Protocol (CDP) — the same low-level interface browser devtools use — to read what's open in your tabs and summarize it. Nothing leaves your machine except the model call itself.



```

You → OpenCode → MiMo V2.5 Free (brain)

&#x20;               → curl + python (tools)

&#x20;                  → Brave CDP :9222 (browser)

&#x20;                     → ALL your open tabs

&#x20;                        → Structured report

```



\---



\## 🚀 Setup



\*\*Requirements:\*\* Brave browser (Chromium-based browsers work too, but commands below assume Brave), Python 3.x, internet connection for the model call.



\### 1. Launch Brave with CDP enabled



```bash

\# Windows

"C:\\Program Files\\BraveSoftware\\Brave-Browser\\Application\\brave.exe" --remote-debugging-port=9222



\# Linux

brave-browser --remote-debugging-port=9222



\# Mac

/Applications/Brave\\ Browser.app/Contents/MacOS/Brave\\ Browser --remote-debugging-port=9222

```



> ⚠️ \*\*Security note:\*\* this opens an unauthenticated local debug port. Anything else on your machine (or network, if exposed) can read your tab contents while it's running. Fine for personal/local use — don't run this flag on a shared or public machine.



\### 2. Verify CDP is running



Visit `http://127.0.0.1:9222/json/list` — you should see your open tabs as JSON.



\### 3. Install dependencies



```bash

pip install websockets

```



\### 4. Install OpenCode



```bash

\# Windows

irm https://opencode.ai/install.ps1 | iex



\# Linux/Mac

curl -fsSL https://opencode.ai/install.sh | bash

```



OpenCode comes with free-tier models pre-configured — MiMo V2.5 Free is what this agent uses. No API key setup required.



\### 5. Run the agent



```bash

cd browser-agent

opencode

```



Then type:

```

@browser-skimmer skim

```



\---



\## 🎯 Commands



| Command | What it does |

|---------|--------------|

| `@browser-skimmer skim` | Full report of ALL tabs |

| `@browser-skimmer skim for deadlines` | Finds dates \& due dates |

| `@browser-skimmer skim for prices` | Finds all prices \& deals |

| `@browser-skimmer skim only reddit` | Only Reddit tabs |

| `@browser-skimmer skim ignore youtube` | Skip YouTube tabs |

| `@browser-skimmer skim for jobs` | Find job listings |

| `@browser-skimmer skim for news` | Headlines \& trending |



\---



\## 💰 Cost



$0.00 — entirely free-tier models, no keys, no signup.



\## 📜 License



MIT

