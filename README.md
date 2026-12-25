# Learn and Feel Labs — learnandfeellabs.com

Official website of **Learn and Feel Labs** — AI, GenAI, Agentic AI, Machine Learning, DBMS, Software Testing and Cybersecurity, explained simply.

By Prof. Parteek Bhatia — 25+ Years of Global Academic Experience.

- Website: https://learnandfeellabs.com/
- YouTube: https://www.youtube.com/@parteekbhatia
- WhatsApp Channel: https://whatsapp.com/channel/0029VbDxkHm1dAwD9RKAPF1n
- DBMastery (free DBMS practice): https://dbms.parteekbhatia.com/
- Book code: https://github.com/bhatiaparteek/ml_with_python/

Learn. Build. Defend.

## Courses on the site

All courses are integrated on the homepage (`#courses`), each with status and a call to action:

- **Cyber Smart: Master Cybersecurity with AI** — 10 episodes + Lab; Episode 1 premieres 26 Dec 2026 (https://youtu.be/TfSFC8uFu6A); Cohort 1 registration opens 26 Dec 2026; course site opening soon (no public course-site URL yet — do not invent one).
- **AI for Everyone** — 10 episodes, launches 1 Jan 2027.
- **Agentic AI for Beginners** — Udemy, coming 1 Feb 2027.
- **DBMS** and **Machine Learning with Python** — free complete courses on YouTube (channel playlists: https://www.youtube.com/@parteekbhatia/playlists).
- **Udemy courses** — DBMS, SQL, PL/SQL, Machine Learning, Explainable AI (certified).

The site also preserves the playlist library, the six books, the podcast, music (The SoulRoom — songs credited to Parteek Bhatia as songwriter, lyrics & composition, and Programming), and the WhatsApp Channel.

## Impact counter — sources

Honest, date-labelled figures on the homepage (`#impact`); reach figures are shown separately and are **never summed** into a registered-learner total:

| Figure | Value | As of / source |
| --- | --- | --- |
| Registered learners | 0 | 24 Dec 2026 — Cyber Smart Cohort 1 registration opens 26 Dec 2026; AI for Everyone launches 1 Jan 2027. Update this count as registrations come in. |
| YouTube subscribers | 30,305 | 23 Dec 2026, Learn and Feel Labs channel |
| Total YouTube views | 1.9M | Dec 2026, channel total |
| Udemy learners | 45K+ | Dec 2026, across Udemy courses |
| WhatsApp Channel followers | 187 | 22 Dec 2026 |

When updating any figure, update its date label at the same time.

## Hosting and DNS (GitHub Pages)

This is a static site (`index.html` + `assets/`), ready to publish on GitHub Pages with the custom domain in the `CNAME` file (`learnandfeellabs.com`).

DNS records needed at the registrar (BigRock) to point the domain at GitHub Pages:

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | bhatiaparteek.github.io |

Notes:

- Keep the BigRock nameservers (dns1–dns4.bigrock.in) so BigRock DNS stays authoritative; add the records above in BigRock's DNS panel.
- In the GitHub repository's Pages settings, set the custom domain to `learnandfeellabs.com` and enable "Enforce HTTPS" once the certificate is issued.
- `learnandfeellabs.in` can redirect to `learnandfeellabs.com` (registrar domain forwarding) once its registrant verification completes.
