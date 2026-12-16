# Hi, I'm Sulthan

I build AI products, backend to browser. Rust and TypeScript, mostly.

```toml
# ~/.claw/agents/sulthan.toml

[agent]
name               = "Sulthan Nauval Abdillah"
role               = "Software Engineer @ RantAI"
location           = "Jakarta, UTC+7"
runtime            = ["rust", "typescript"]
hallucination_rate = "low, I check my own outputs"

[agent.behavior]
reply_in_groups = "only when addressed"   # I shipped this rule. I also follow it.
```

## What I'm running right now

**[RantAI-Claw](https://github.com/RantAI-dev/RantAIClaw)**, a Rust runtime for AI employees. I build these parts of it:

- `channels`: the agent lives in Telegram, Discord, Slack, WhatsApp and Lark. In group chats it only talks when someone mentions it.
- `memory`: every conversation keeps its own notes, so group guests can't read the owner's diary.
- `skills`: install, update and remove ClawHub skills from the CLI, TUI or web. A tampered download fails the SHA-256 check and never loads.
- `scheduler`: jobs you can pause, edit and rerun, or just ask for one in chat.
- `approvals`: the agent asks before it runs anything risky. Group guests only get the tools the owner allows.

**[RantAI-Lakehouse](https://github.com/RantAI-dev/RantAI-Lakehouse)**, a data lakehouse with its own dashboards. I build these parts of it:

- `copilot`: ask for a chart, a filter or a weekly PDF report in chat, and it builds it. It still asks before sharing anything.
- `query-studio`: a SQL editor for ClickHouse and Trino. It autocompletes your columns, saves your queries, and explains why your SQL broke.

## Before that

**[RantAI-Agents](https://github.com/RantAI-dev/RantAI-Agents)**, an agent platform in TypeScript:

- a visual workflow builder with 28 node types, so teams automate AI work without code
- 12 chat artifact types (PDF, PPTX, XLSX, notebooks, React apps), with validators that reject broken LLM output

## Side quests

Apps I built for myself and still run. Only Jatahin! has public code; the others link to the live app.

- **[Oⁿshi](https://onshi48.vercel.app)**: a fan-made replay site for free JKT48 lives on IDN Live. A worker records every free live with ffmpeg, joins lives cut by a dropped connection into one mp4, and replays the chat in sync. Web push per member, up to four lives at once. Next.js on Vercel, the worker on a VM that redeploys itself from CI.
- **[Jatahin!](https://github.com/sulthannauval/jatahin)** ([live](https://jatahin-app.vercel.app)): a personal finance app for exactly one user, me. Monthly budgets, savings kept apart, recurring bills, and an Android build that reads e-money card balances over NFC. It replaced my old Google Sheets tracker.
- **[Simpanin](https://simpanin-app.vercel.app)**: paste a TikTok, Instagram or X link, pick the slides you want, save them. Every extractor has a timeout and typed errors with plain messages, and a scheduled canary checks them against real posts.
- **SugarCare**: a 1D CNN in TensorFlow that tells apart 13 types of diabetes from 10 clinical features, trained on 20K+ patient records. My Bangkit Academy capstone.
- **IEEE AGERS 2025**: co-author of a paper on web-based DVB-T2 coverage mapping for Indonesia, using the ITU-R P.1546-6 model.

## Long-term memory

I came into software from machine learning: Computer Engineering at Telkom University (GPA 3.87), the Bangkit Academy ML path, and a stack of DeepLearning.AI TensorFlow specializations. I spent two years as a lab assistant teaching Python, C and AI practicums, coordinated 12 assistants, and won "Most Favored Assistant" twice. Teaching is still the fastest way I know to find out whether I actually understand something.

Hot take, open to debate:

```diff
  ## indomie-flavors.md
+ Cabe Ijo       // the top pick
+ Goreng         // the OG, still undefeated
+ Ayam Bawang    // light, but it hits the spot
- Soto           // way too salty
- Rendang        // just go buy nasi padang
```

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=rust,ts,py,c,nextjs,react,postgres,sqlite,tensorflow,docker,kubernetes,git&perline=12" alt="Core stack" />
</p>

Also: Axum, Tokio, ClickHouse, Trino, LLMs, RAG.

## Uptime

<p>
  <!-- Hidden while the public github-readme-stats server is down.
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=sulthannauval&show_icons=true&hide=stars,issues&show=reviews&include_all_commits=true&hide_rank=true&card_width=420&theme=tokyonight&bg_color=00000000&hide_border=true&border_radius=10" alt="GitHub stats" />
  -->
  <img src="https://streak-stats.demolab.com?user=sulthannauval&theme=tokyonight&background=00000000&hide_border=true&border_radius=10&card_width=420&card_height=170" alt="GitHub streak" />
</p>

## Ping me

```text
#general  recruiter  anyone here building agents in Rust?
#general  recruiter  @sulthan
#general  sulthan    hi! that's me. let's talk:
```

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sulthannauval/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:sulthannauval2@gmail.com)
[![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/sulthannauval)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/sulthannauval_/)
[![Spotify](https://img.shields.io/badge/Spotify-1DB954?style=flat&logo=spotify&logoColor=white)](https://open.spotify.com/user/n28qrj4ikqa1nf01n2fih21kr?si=6aa5854d61cc4275)
