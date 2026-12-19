<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0d1117&height=150&section=header&text=YOGA%20ANGGA%20SAPUTRA&fontSize=34&fontColor=f0b90b&fontAlignY=42&desc=systems%20that%20trade%20while%20i%20sleep&descAlignY=66&descSize=16&descColor=8b949e" width="100%"/>

<a href="https://github.com/YogaAnggaSaputra">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=1100&color=F0B90B&center=true&vCenter=true&width=700&lines=%24+engine+status+%E2%80%94+live%2C+scanning+every+5+seconds;%24+risk+check+%E2%80%94+stop+loss+resting+on-exchange;%24+deploy+%E2%80%94+2-core+vps%2C+zero+ai%2C+fully+deterministic;%24+philosophy+%E2%80%94+risk+before+returns" alt="terminal"/>
</a>

[![followers](https://img.shields.io/github/followers/YogaAnggaSaputra?label=followers&style=flat-square&color=f0b90b&labelColor=161b22)](https://github.com/YogaAnggaSaputra)
[![views](https://komarev.com/ghpvc/?username=YogaAnggaSaputra&color=f0b90b&style=flat-square&label=profile+views)](https://github.com/YogaAnggaSaputra)

</div>

I build autonomous trading systems that run unattended on small servers,
and Android apps for people who need them. Everything below is running
in production or shipped — no tutorial projects.

## Currently running

<table>
<tr>
<td width="50%" valign="top">

### [trading-engine](https://github.com/YogaAnggaSaputra/trading-engine)

Autonomous quantitative engine for Binance Futures, written in Rust as a
37-crate modular monolith. It scans 500+ pairs every five seconds, gates
entries through uncertainty, regime-matched strategies, and risk/reward
checks, sizes positions by capital tier, and parks its stop loss on the
exchange itself — so protection survives even if the server dies.

Hardened for a $5 account: maker-limit entries, post-stop-loss cooldown,
fee-drain guard, private user-data stream reconciliation. Private
observatory UI over Tailscale, read-only by design.

`Rust` `Tokio` `Axum` `SQLite` `React` `TypeScript`

</td>
<td width="50%" valign="top">

### [freqtrade-trading-bot](https://github.com/YogaAnggaSaputra/freqtrade-trading-bot)

The system that came before the Rust engine, and the reason it exists.
Freqtrade core surrounded by microservices: a risk gateway with
leverage-aware sizing, ML inference, regime classification, shadow
trading that scores counterfactual exits, and a champion–challenger
pipeline that only promotes models on evidence.

Its dry-run autopsy — 659 rejected entries traced to a sizing bug —
is documented in the repo.

`Python` `Freqtrade` `Docker` `PostgreSQL` `Redis`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### [forex-engine](https://github.com/YogaAnggaSaputra/forex-engine)

The crypto engine's sibling, pointed at the seven majors. A Rust daemon
does the thinking — regime, currency strength, risk-first sizing at 1%
per trade with a 3% daily drawdown cap — while a thin MQL5 bridge EA
inside MetaTrader 5 only carries data and orders over a local socket.
Running beside the crypto engine on the same 2-core VPS, against an
Exness demo account, with its own read-only Meridian dashboard over
Tailscale. Seven majors, one meridian.

`Rust` `MQL5` `MetaTrader 5` `Exness` `SQLite` `Tailscale`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [VoiceBoard](https://github.com/YogaAnggaSaputra/VoiceBoard-Papan-Komunikasi-AAC-Bahasa-Indonesia)

Augmentative communication board for Android, in Bahasa Indonesia.
People with autism, cerebral palsy, Down syndrome, or post-stroke
aphasia compose sentences from picture symbols; the phone speaks them
aloud. Built because the existing tools didn't speak our language.

`Kotlin` `Android` `Text-to-Speech` `Accessibility`

</td>
<td width="50%" valign="top">

### Smaller things

**[Convertx](https://github.com/YogaAnggaSaputra/Convertx)** — Android
utility app in Kotlin.

**[Laundry](https://github.com/YogaAnggaSaputra/Laundry)** — laundry
management app, Java/Android, downloadable APK.

More experiments live in private repos until they earn their way out.

</td>
</tr>
</table>

## How I work

- **Risk is designed first.** Every strategy ships with its kill switch,
  circuit breakers, and position limits before its entry logic.
- **Thresholds need receipts.** A gate only moves when funnel counts and
  simulations say it should — never on a feeling after a red trade.
- **Small servers, honest engineering.** If it can't run on 2 cores and
  4 GB of RAM, it's overbuilt.
- **Deterministic over clever.** The live engine uses no AI/ML at all.
  Same inputs, same decisions, fully auditable.

## Stack

![Rust](https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=f0b90b)
![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=f0b90b)
![Kotlin](https://img.shields.io/badge/Kotlin-161b22?style=flat-square&logo=kotlin&logoColor=f0b90b)
![Java](https://img.shields.io/badge/Java-161b22?style=flat-square&logo=openjdk&logoColor=f0b90b)
![TypeScript](https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=f0b90b)
![Docker](https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=f0b90b)
![Linux](https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=f0b90b)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=f0b90b)
![Redis](https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=f0b90b)
![SQLite](https://img.shields.io/badge/SQLite-161b22?style=flat-square&logo=sqlite&logoColor=f0b90b)
![Tailscale](https://img.shields.io/badge/Tailscale-161b22?style=flat-square&logo=tailscale&logoColor=f0b90b)
![Android](https://img.shields.io/badge/Android-161b22?style=flat-square&logo=android&logoColor=f0b90b)

## Activity

<div align="center">

![stats](https://github-readme-stats.vercel.app/api?username=YogaAnggaSaputra&show_icons=true&theme=github_dark&hide_border=true&title_color=f0b90b&icon_color=f0b90b&text_color=c9d1d9&bg_color=0d1117)
![languages](https://github-readme-stats.vercel.app/api/top-langs/?username=YogaAnggaSaputra&layout=compact&theme=github_dark&hide_border=true&title_color=f0b90b&text_color=c9d1d9&bg_color=0d1117)

![streak](https://streak-stats.demolab.com?user=YogaAnggaSaputra&theme=github-dark-blue&hide_border=true&background=0d1117&ring=f0b90b&fire=f0b90b&currStreakLabel=f0b90b)

![contribution graph](https://github-readme-activity-graph.vercel.app/graph?username=YogaAnggaSaputra&theme=github-compact&hide_border=true&area=true&bg_color=0d1117&color=f0b90b&line=f0b90b&point=ffffff)

</div>

<div align="center">

`Indonesia` · `building in public` · `the engine is probably scanning right now`

<img src="https://capsule-render.vercel.app/api?type=rect&color=0d1117&height=60&section=footer" width="100%"/>

</div>
