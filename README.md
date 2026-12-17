<div align="center">
  <img src="assets/eclipse-banner.gif" width="100%" alt="Abhinav Dwivedi: full-stack, open source, Bitcoin and Nostr" />
</div>

<img align="right" width="28%" src="https://github.com/user-attachments/assets/72bc4b46-063b-4d3a-b7e5-07031d1b44da" alt="" />

### Hi, I'm Abhinav 👋

Full-stack developer (**TypeScript · React · Next.js · Node**) from Lucknow, India. I contribute to Bitcoin and Nostr open source and fix bugs I find by reading the code.

- 🌱 **10 PRs merged upstream** since 28 Nov 2026: Shopstr, nostream, Jam
- 🐞 **7 bugs found and reported** in Shopstr, each fixed with a test
- 🔭 Working toward **Summer of Bitcoin, GSoC, C4GT and LFX** in 2027
- 🎓 B.Tech CSE, DSMNRU Lucknow

<br clear="right" />

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-abhinavdvd.cv-111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://abhinavdvd.cv) [![Open source](https://img.shields.io/badge/Open_source-full_list-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://abhinavdvd.cv/open-source) [![Resume](https://img.shields.io/badge/Resume-PDF-d14836?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://abhinavdvd.cv/AbhinavDwivedi.pdf) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhinav-dwivedi-b074a136a) [![X](https://img.shields.io/badge/X-000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Abhinav_dvd)

</div>

## 🌱 Open source

**10 PRs merged upstream since 28 Nov 2026 · 15 more in review · 7 bugs found and reported by me**

I pick an issue, reproduce it, write a test that fails without the fix, fix it, and answer the review myself. Most of my Shopstr PRs fix bugs I found by reading the code.

### Merged

| Project | What it is | Merged PRs |
|---|---|---|
| [**Shopstr**](https://github.com/shopstr-eng/shopstr) | Bitcoin + Nostr marketplace (Next.js, TypeScript) | **7**: [#704](https://github.com/shopstr-eng/shopstr/pull/704) · [#716](https://github.com/shopstr-eng/shopstr/pull/716) · [#760](https://github.com/shopstr-eng/shopstr/pull/760) · [#762](https://github.com/shopstr-eng/shopstr/pull/762) · [#808](https://github.com/shopstr-eng/shopstr/pull/808) · [#900](https://github.com/shopstr-eng/shopstr/pull/900) · [#915](https://github.com/shopstr-eng/shopstr/pull/915) |
| [**nostream**](https://github.com/cameri/nostream) | Nostr relay, 840+ ★ | **2** fixes, landed through the maintainers' cherry-pick flow: [#1279](https://github.com/cameri/nostream/pull/1279) · [#1415](https://github.com/cameri/nostream/pull/1415) |
| [**Jam**](https://github.com/joinmarket-webui/jam) | JoinMarket web UI (Bitcoin privacy), 330+ ★ | **1**: [#1691](https://github.com/joinmarket-webui/jam/pull/1691) |

<details>
<summary><b>What these PRs fixed</b></summary>

- **Shopstr [#915](https://github.com/shopstr-eng/shopstr/pull/915):** the wallet Pay modal kept showing a stale Lightning fee reserve after the invoice changed.
- **Shopstr [#762](https://github.com/shopstr-eng/shopstr/pull/762):** the discount-code API answered 500 for a percentage outside 0–100; it now answers 400, with 10 tests.
- **Shopstr [#808](https://github.com/shopstr-eng/shopstr/pull/808):** MCP tools published listings whose unreadable expiry date meant they never expired.
- **Shopstr [#900](https://github.com/shopstr-eng/shopstr/pull/900):** the chat shipping form accepted a negative delivery time and promised the buyer a date in the past.
- **Shopstr [#704](https://github.com/shopstr-eng/shopstr/pull/704), [#716](https://github.com/shopstr-eng/shopstr/pull/716), [#760](https://github.com/shopstr-eng/shopstr/pull/760):** duplicate relay modals, and a stray "0" rendered for quantity 0 and for a 0-star testimonial.
- **nostream [#1279](https://github.com/cameri/nostream/pull/1279):** one admin request could grow a settings array to 2 billion slots; out-of-range indexes are now rejected.
- **nostream [#1415](https://github.com/cameri/nostream/pull/1415):** admin console buttons now pass WCAG AA contrast, checked by a test that computes the ratio.
- **Jam [#1691](https://github.com/joinmarket-webui/jam/pull/1691):** the earn report can be sorted with the keyboard and by screen readers (`<button>` + `aria-sort`).

</details>

### Bugs I found and reported

[#715](https://github.com/shopstr-eng/shopstr/issues/715) · [#759](https://github.com/shopstr-eng/shopstr/issues/759) · [#761](https://github.com/shopstr-eng/shopstr/issues/761) · [#807](https://github.com/shopstr-eng/shopstr/issues/807) · [#899](https://github.com/shopstr-eng/shopstr/issues/899) · [#914](https://github.com/shopstr-eng/shopstr/issues/914) (all fixed by my merged PRs) · [#952](https://github.com/shopstr-eng/shopstr/issues/952) (fix in review)

### In review

| Program | Project | PRs |
|---|---|---|
| Summer of Bitcoin | Shopstr | [#953](https://github.com/shopstr-eng/shopstr/pull/953): swap received Cashu ecash at the mint (NUT-03) before storing it |
| Summer of Bitcoin | nostream | 3 fixes in the maintainers' fork flow, 2 of them in Rust |
| GSoC (MetaBrainz) | BookBrainz | [#1429](https://github.com/metabrainz/bookbrainz-site/pull/1429) · [#1430](https://github.com/metabrainz/bookbrainz-site/pull/1430): revision history for languages, publishers and release dates |
| GSoC (MetaBrainz) | ListenBrainz | [#4056](https://github.com/metabrainz/listenbrainz-server/pull/4056) (React widget) · [#4057](https://github.com/metabrainz/listenbrainz-server/pull/4057) (Flask API endpoint) |
| C4GT (Medic) | Community Health Toolkit | [cht-core #11566](https://github.com/medic/cht-core/pull/11566) · [cht-conf #843](https://github.com/medic/cht-conf/pull/843) · [cht-conf #844](https://github.com/medic/cht-conf/pull/844) |
| LFX (CNCF) | Flatcar Nebraska · Karmada | [nebraska #1718](https://github.com/flatcar/nebraska/pull/1718) (error boundaries) · [dashboard #857](https://github.com/karmada-io/dashboard/pull/857) (state components) |
| Lucknow AI Labs | lucknow-live-events | [#124](https://github.com/LucknowAI/lucknow-live-events/pull/124) · [#125](https://github.com/LucknowAI/lucknow-live-events/pull/125): admin dashboard redirect, platform settings in Add Source |

[All my merged PRs →](https://github.com/pulls?q=is%3Apr+author%3Alearnerabhinavdwivedi-droid+is%3Amerged+-user%3Alearnerabhinavdwivedi-droid) · [Open PRs →](https://github.com/pulls?q=is%3Apr+author%3Alearnerabhinavdwivedi-droid+is%3Aopen+-user%3Alearnerabhinavdwivedi-droid)

## 🚀 Projects

| Project | Stack | What it does |
|---|---|---|
| [**Cosmosyy**](https://github.com/learnerabhinavdwivedi-droid/cosmosyy) | React · TypeScript · Three.js · Rapier | Fly 20 real NASA missions on terrain built from LROC imagery. 681 narrated logs in English and Hindi, 268 automated tests. |
| [**KaushalPath**](https://github.com/learnerabhinavdwivedi-droid/kaushalpath) · [live](https://kaushalpath-phi.vercel.app) | FastAPI · React · LightGBM · FAISS | Explainable vocational-career recommender (SIH 2026): sentence-transformer + FAISS retrieval, LightGBM re-ranking, a reason code for every result. |
| [**Prompty**](https://github.com/learnerabhinavdwivedi-droid/prompty) · [live](https://promptyy-eta.vercel.app) | Next.js · Drizzle · Postgres | LLM prompt compression checked against the real GPT-4, Claude and Gemini tokenizers: 12–15% fewer tokens, under 20 ms. Ships an npm SDK. |
| [**VoiceTrace**](https://github.com/learnerabhinavdwivedi-droid/VoiceTrace.) · [live](https://voice-trace-delta.vercel.app) | Python · Asterisk · Twilio | Detects AI voice-cloning fraud during a live call. 1st position, SIH 2026 internal round. |

## 🏆 Achievements

- 🥇 **1st place, Assistive Technology track, SPIRIT 3.0 Buildathon** (Oct 2026): MissingWhisper, sign language to real-time speech with 3D avatars
- 🥇 **1st position, SIH 2026 internal hackathon**: VoiceTrace
- 🥈 **Runner-up, Hack-e-Awadh 2026** by Lucknow AI Labs: top 20 of 600+ teams
- 🌱 **Social Summer of Code 2026** contributor
- 📄 Research papers: *Affective Computing in Human-Robot Interaction* · *The Role of Artificial Intelligence in Healthcare*

## 🛠️ Tech

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,react,nextjs,nodejs,express,fastapi,tailwind,postgres,mongodb,jest,githubactions,rust&perline=14" alt="TypeScript, JavaScript, Python, React, Next.js, Node.js, Express, FastAPI, Tailwind, PostgreSQL, MongoDB, Jest, GitHub Actions, Rust" />
</div>

**Bitcoin & Nostr:** Lightning invoices · Cashu ecash (NUTs) · Nostr events and NIPs · **Testing:** Jest · Vitest · React Testing Library · pytest · **Learning:** Rust

<div align="center">

<img src="https://streak-stats.demolab.com/?user=learnerabhinavdwivedi-droid&theme=dark&hide_border=true" alt="GitHub streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/learnerabhinavdwivedi-droid/learnerabhinavdwivedi-droid/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/learnerabhinavdwivedi-droid/learnerabhinavdwivedi-droid/output/github-snake.svg">
  <img alt="Contribution graph" src="https://raw.githubusercontent.com/learnerabhinavdwivedi-droid/learnerabhinavdwivedi-droid/output/github-snake.svg" width="100%">
</picture>

📫 [learnerabhinavdwivedi@gmail.com](mailto:learnerabhinavdwivedi@gmail.com) · [abhinavdvd.cv](https://abhinavdvd.cv) · [YouTube](https://www.youtube.com/@Abhinav_dvd)

</div>
