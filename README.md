# Telegram Group Bot (stateless, webhook, Render)

## 1. Telegram setup
1. @BotFather → `/newbot` → token copy karein (`BOT_TOKEN`).
2. @BotFather → `/setprivacy` → bot chunein → **Disable**.
3. Bot ko group me add karke **Admin** banayein: *Delete messages* aur *Ban users* rights.
   (Privacy change bot add karne ke baad kiya ho to bot ko remove karke dobara add karein.)

## 2. API keys (kam se kam ek)
| Provider | Key kahan se | Web search |
|---|---|---|
| Gemini | aistudio.google.com | Google Search grounding |
| OpenRouter | openrouter.ai/keys | haan (search ka alag charge) |
| Groq | console.groq.com/keys | sirf gpt-oss models |
| Custom (OpenAI-compatible) | aapka vendor | nahi, sirf chat |

## 3. Render deploy
1. `bot.py`, `requirements.txt`, `README.md` ek **private** GitHub repo me daalein.
2. Render → New → **Web Service** → repo select.
   - Build command: `pip install -r requirements.txt`
   - Start command: `python bot.py`
   - Health check path: `/health`
   - Instance: **Starter (paid)**. Free instance idle hone par so jata hai, to scheduled digests miss honge.
   - Instances: **1** (memory state ek hi process me hai).
3. **Environment** tab me neeche wale variables add karein → Deploy.

## 4. Environment variables
Value bina quotes ke likhein. Key/token kabhi code ya GitHub me na daalein.

### Zaroori
| Key | Example | Note |
|---|---|---|
| BOT_TOKEN | `123456:AA...` | BotFather wala |
| PYTHON_VERSION | `3.12.8` | Render ke liye |

`WEBHOOK_URL` Render par khali chhod sakte hain (apne aap service URL le leta hai).
Custom domain ho to `https://bot.example.com` (bina `/telegram`).

### AI
| Key | Example |
|---|---|
| GEMINI_API_KEY | `key1` ya rotation ke liye `key1,key2` |
| GEMINI_MODEL | `gemini-3.8-flash` (default) |
| OPENROUTER_API_KEY | `sk-or-...` |
| OPENROUTER_MODEL | `openrouter/auto` (default) ya koi bhi model ID |
| GROQ_API_KEY | `gsk_...` |
| GROQ_MODEL | `openai/gpt-oss-120b` (default) |
| AI_PROVIDERS | `gemini,openrouter,groq,custom` (fallback order) |
| CUSTOM_API_KEY / CUSTOM_BASE_URL / CUSTOM_MODEL | `xxx` / `https://api.vendor.com/v1` / `model-name` |

Ek aur vendor jodna ho: `AI_PROVIDERS` me naam add karein (jaise `myvendor`) aur
`MYVENDOR_API_KEY`, `MYVENDOR_BASE_URL`, `MYVENDOR_MODEL` set karein.

### Settings (optional)
| Key | Default | Note |
|---|---|---|
| TIMEZONE | `Asia/Kolkata` | |
| ALLOWED_DOMAINS | (khali = har link delete) | `youtube.com,tradingview.com` (subdomains included; `youtu.be` alag likhein) |
| MAX_STRIKES | `3` | |
| STRIKE_ACTION | `mute` | ya `ban` |
| MUTE_MINUTES | `60` | |
| OWNER_ID | (khali) | aapki numeric Telegram ID; username se zyada safe |
| MORNING_TIME / AFTERNOON_TIME / EVENING_TIME | `09:00` / `14:00` / `20:00` | `off` se band |
| PRE_EVENT_HOURS | `6` | CPI/FOMC se kitne ghante pehle |
| EXTRA_EVENTS | (khali) | `2028-01-12 CPI,2028-01-26 FOMC` |
| AI_COOLDOWN_SECONDS | `10` | per user, admins exempt |
| WEBHOOK_SECRET | token se auto | sirf A-Z a-z 0-9 _ - |

## Group lock
Bot sirf us group me chalta hai jiska **creator** `@Rohit33_33` (ya `OWNER_ID`) hai.
Kisi aur group me add hone par wahan se nikal jata hai. Restart ke baad group me ek message aane
tak scheduled posts nahi jate.

## Commands
`/ask`, `/search`, `/price`, `/me`, `/help`, @mention ya bot ke message par reply.
Admin: `/warn` `/mute 30m|2h|1d` `/unmute` `/ban` `/unban` (reply, user ID ya @username).

## Group features
- Naye member ko welcome + rules. `/rules`, `/info`, `/report`.
- Group details `bot.py` ke "group info" section me hain; badalne ke liye wahi edit karke redeploy karein.
- `t.me/freefundedcodes` allowed hai, baaki t.me links delete honge. Aur exact links: `ALLOWED_LINKS=t.me/abc,t.me/xyz`.

## AI jawab na de to
Group me admin `/aicheck` bheje: har provider ka ✅/❌ aur error dikhega.

## DM aur replies
Private chat me koi bhi bot se baat kar sakta hai (`DM_DAILY_LIMIT`, default 30 per user).
Group me @mention/reply par jawab; har message par chahiye to `GROUP_REPLY=all`.

## Limitations
- Restart/redeploy par strikes, chat context aur username map reset ho jate hain.
- Restart ke waqt jo scheduled time nikal gaya, woh digest dobara nahi aata.
- CPI/FOMC dates 2027 tak built-in hain; government dates badal sakti hai, to check karte rahein.
- Recent group messages aur sender ka naam/ID aapke chune hue AI provider ko bheje jate hain.
