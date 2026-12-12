# giorgiopapitto.eu — process record

Updated Sunday 13 December 2026, 00:43 Europe/Rome (CET).

This is the record of how the site was built and what is waiting. It was checked against the live site, `main`, draft pull request [#2](https://github.com/giorgio-pap/website-science/pull/2), and the earlier chats on this repository. Times below are Europe/Rome. June and September 2026 were on summer time (CEST, UTC+2). December 2026 is on standard time (CET, UTC+1).

The file lives in the repository so it can be reread. The Pages workflow removes it before upload, so it does not become a page on giorgiopapitto.eu.

---

## Where things stand

| | |
|---|---|
| Live site | [https://www.giorgiopapitto.eu/](https://www.giorgiopapitto.eu/) — HTTP 200 on 13 December 2026. Last deployed Wednesday 30 September 2026, 20:28 CEST (`Last-Modified: Wed, 30 Sep 2026 18:28:10 GMT`). |
| Live identity | Project Manager at GAIA. Hero eyebrow: “Digital Therapeutics · Cognitive Neuroscience”. Experience date: **Oct 2023–present**. |
| January draft | Branch `cursor/merz-heor-draft-02a1`, draft pull request [#2](https://github.com/giorgio-pap/website-science/pull/2). Last commit `ef21d50`, Wednesday 30 September 2026, 20:52 CEST. Open, unmerged. |
| Draft identity | HEOR Project Manager at Merz Therapeutics. GAIA closed at **Oct 2023–Nov 2026**. Merz opens at **Jan 2027–present**. |
| Intended publish day | **20 January 2027**. Nothing is queued to do that automatically. |
| Employment dates you gave | Last day at GAIA: last day of November 2026. First day at Merz: 1 January 2027. |

As of this update, November 2026 has ended. The live page still describes the GAIA role as current. The Merz page stays off the live site until you say to merge pull request #2. You said you would read it before it goes live.

---

## Two copies of the site

### Live (`main`)

Static site. No build step. GitHub Actions (`.github/workflows/pages.yml`) deploys the repository root to GitHub Pages on every push to `main`. Custom domain `giorgiopapitto.eu` is in `CNAME`. The repository is public.

What a visitor gets today:

- Hero: “Project Manager at GAIA · PhD in Cognitive Neuroscience”, with the digital-therapeutics lede and a “Get in touch” button.
- About: literature, linguistics, Max Planck, then current digital-therapeutics work. Under that, a ListenBrainz card for [gio_pap](https://listenbrainz.org/user/gio_pap/). If something is playing it says “Listening now”; otherwise “Last played”. If ListenBrainz does not answer, the card stays hidden. The card is light green and uses the ListenBrainz honeycomb.
- Skill line: a flat tag list (digital therapeutics, project management, evidence synthesis, health economics, and the methods tags).
- Experience: GAIA (Oct 2023–present, Hamburg, remote), Max Planck (Apr 2018–Sep 2023), RWTH Aachen (Sep 2017–Feb 2018). One paragraph per role, no bullets.
- Research, publications, talks, and a section titled Curriculum (nav and heading). Under it, a subgroup labelled Education. The PhD line says “Defended 2024”. Role and degree titles are `h3`.
- Contact button text: “Get in touch”. Email `info.giorgiopapitto@gmail.com`, Google Scholar, LinkedIn `https://www.linkedin.com/in/g-pap`.
- Footer: copyright, Datenschutz (`/privacy.html`), Impressum (`/impressum.html`). `/datenschutz.html` redirects to the privacy page.
- Consent banner: Analytics stays off until Accept. Decline and Accept are the same outline style in light and dark. Decline clears Analytics cookies. The choice can be changed from the privacy page.
- Fonts: Inter and Newsreader are files in `fonts/`. Pages do not call Google Fonts.
- Theme: light/dark toggle, choice remembered, applied in `<head>` so the first paint matches the saved theme. `theme-color` is emerald `#07794d`.
- Social preview: `og.png` at 1200×630. `og:url` matches the canonical URL `https://www.giorgiopapitto.eu/`.
- Structured data: `jobTitle` “Project Manager”, `worksFor` “GAIA”.
- Measurement ID, loaded only after Accept: `G-89HEVGDWX1` (named in `main.js` and on the privacy page).

Impressum and the privacy controller block use the address you confirmed you can be reached at: Via Provinciale 28, 03011 Alatri (FR), Italy.

### January draft (pull request #2 only)

Same site chrome as live: ListenBrainz card, consent banner, self-hosted fonts, Impressum, privacy page, contrast and theme fixes. The difference is the page about the work.

Checked on the branch head `ef21d50` on 13 December 2026. This is the text in the file now.

**Title and structured data.** “Giorgio Papitto — Health economics and neuroscience”. `jobTitle` “HEOR Project Manager”. `worksFor` “Merz Therapeutics”. `alumniOf` lists the Max Planck Institute, Bologna, and Sapienza. Image is `og.png`.

**Hero.**

- Eyebrow: Health economics · Neuroscience
- Role: HEOR Project Manager at Merz Therapeutics
- Lede: “I work on the evidence that decides whether patients get access to new treatments. I came here the long way, through literature, linguistics and brain research.”
- Buttons: “See my work” and “Contact”

**About.**

1. Literature and linguistics in Rome and Bologna, then a PhD at the Max Planck Institute in Leipzig.
2. Research taught planning and care with conclusions, and a preference for the practical side.
3. “That led me to digital therapeutics. For three years I worked at GAIA on apps across indications, looking at patient data and the evidence behind them. I also supported partnerships with pharma companies in Europe, Asia and the US.”
4. “Since January 2027 I have been working in health economics and outcomes research at Merz Therapeutics in Frankfurt.”
5. Badminton, poetry, Wilco and Swans.

The words depression and insomnia are not in this file.

**Tags**, grouped:

- Work — Health economics · HTA · Market access · Real-world evidence · Evidence synthesis · Project management
- Methods — Study design · Statistics · Meta-analysis · Python · R
- Research background — fMRI · EEG · TMS · Eye tracking

**Experience.**

- Jan 2027–present, Frankfurt (hybrid). HEOR Project Manager, Merz Therapeutics. “I work on health-economic and outcomes projects that support market access for our treatments.” Points: cost-effectiveness models, budget-impact models, literature reviews and real-world evidence studies; work with global and country teams for HTA submissions and payer talks; main area neurology and movement disorders.
- Oct 2023–Nov 2026, Hamburg (remote). Project Manager, GAIA. “GAIA develops digital therapies, apps used across indications.” Points: patient-outcome and usage data; clinical and real-world evidence for partners, reimbursement and internal decisions; partnering in Europe, Asia and the US.
- Apr 2018–Sep 2023, Leipzig. Doctoral Researcher, Max Planck Institute for Human Cognitive and Brain Sciences. Points include “co-organised workshops” (no count of workshops).
- Sep 2017–Feb 2018, Aachen. Research Assistant, RWTH Aachen University. One point, “Ran the TMS experiments for my master's thesis”, with no full stop.

There is no December 2026 employer. The gap between the last day of November and 1 January stays visible.

**Research.** Intro asks whether language and action share one brain system. The language-and-action card says neighbouring parts of Broca's area seem to do different jobs. The sign-language card is affirmative: sign language uses the same core language network, as sound or as signs. The negation you asked to drop is gone.

**Education** (nav label and heading; the section id is still `curriculum`).

- PhD in Psychology / Cognitive Neuroscience (summa cum laude), Leipzig. Defended 2024.
- MA in Italian Studies, European Literary Cultures and Linguistics (summa cum laude), Bologna.
- BA in Languages, Cultures, Literature and Translation (summa cum laude), Sapienza, “including an Erasmus+ year at the University of Tübingen (2014–2015).”

Teaching and Service sit under Education. Posters sit inside “Show posters”.

**Contact.** “If you'd like to talk about health economics, research or anything on this page, write to me. I'm happy to hear from you.”

**Footer.** Copyright, Datenschutz, Impressum. The earlier preview’s footer line “Health economics · cognitive neuroscience.” is not in this version of `index.html`.

---

## Decisions that still hold

These came from you on 30 September 2026 and are in the draft file.

| Topic | Decision |
|---|---|
| GAIA end | Last day of November 2026. On the page: Oct 2023–Nov 2026. |
| Merz start | 1 January 2027. On the page: Jan 2027–present, and “Since January 2027 I have been working…”. |
| When the site changes | 20 January 2027, after you have read the draft. |
| Hero | “Health economics · Neuroscience”. Role line has no PhD. Lede is the two sentences above. Button says Contact. |
| GAIA scope | “Apps across indications.” Named conditions stay off the page. |
| Regions | “Europe, Asia and the US” in the About paragraph and in the GAIA bullet. |
| Merz bullets | Cost-effectiveness, budget impact, literature reviews, real-world evidence, HTA and payer work, neurology and movement disorders. You said these should be ok, and that you would check before going live. |
| Workshops | “co-organised workshops”, with no number. |
| Sign-language card | Leave the negation out. |
| Education titles | “PhD in …”, “MA in …”, “BA in …”. Erasmus year sits inside the BA entry. |
| Aachen | The single bullet has no full stop. |
| Section names | Curriculum becomes Education. Posters sit behind Show posters. |
| Consortia Care | Removed from the media list, on the live site and on the draft. |
| Spelling and dashes | British spelling in site copy. Date ranges use an en dash with no spaces. Paper titles stay as published. |
| Address | Via Provinciale 28, 03011 Alatri (FR), Italy, because you are reachable there. On the Impressum and in the privacy controller block. |
| Analytics | Off until Accept. Decline clears the Analytics cookies. |
| Fonts | Self-hosted Inter and Newsreader. |
| ListenBrainz | Live already, and also on the draft. User `gio_pap`. |
| Merz communications | The September chat advised checking Merz HR or communications before the employer name goes public. The chat has no confirmation that this was done. |

---

## What happened, in order

### 15–16 June 2026 — the site replaced Google Sites

Chat for that build is not in this repository’s agent list. The record is pull request [#1](https://github.com/giorgio-pap/website-science/pull/1), “Modern minimalist redesign of giorgiopapitto.eu + GitHub Pages migration”, merged Tuesday 16 June 2026, 10:31 CEST.

Initial commit `43d52ad` was Monday 15 June 2026, 23:55 CEST. The redesign is a static page: `index.html`, `styles.css`, `main.js`. Editorial serif (Newsreader) and Inter, one accent colour, light/dark toggle, sections About through Contact. Positioning at the time: research background, and current work in digital therapeutics at GAIA from October 2023. Copy was meant to be short and plain.

`README.md` still describes that migration, including a preview URL under the old account `giorgio-p-gaia/webistes` and GoDaddy steps from Google Sites to GitHub Pages. The live repository is `giorgio-pap/website-science`, and the custom domain has been serving this site since June. The README was not rewritten after that.

### 16 June – 8 August 2026 — edits made on GitHub

These commits are by `giorgio-p`, from the GitHub web editor (“Update index.html”, “Add files via upload”). No agent chat in this repository covers them.

| When (CEST) | What the commit did |
|---|---|
| 16 June, 10:56 | Created `CNAME`. |
| 16 June, 11:46–12:10 | Three updates to `index.html`, then `robots.txt`, `sitemap.xml`, `404.html`. |
| 16 June, 23:57 and 17 June, 00:04 | Sitemap and `CNAME` updated again. |
| 17 June, 00:21–00:29 | Two updates to `styles.css`, favicon deleted, then “Add files via upload”. |
| 21 June, 22:13–22:15 | Sitemap and robots updated. |
| 28 June, 23:20–23:22 | `404.html` and `index.html` updated. |
| 8 August, 23:25 | `index.html` updated. |

The next change after 8 August is the ListenBrainz work on 30 September.

### 30 September 2026 — the update chat

One chat did the September work: [Website update preparation](https://cursor.com/agents/bc-f44068da-21f0-4769-8b16-c50eee8202a1), opened Wednesday 30 September 2026, 15:14 CEST. Last message in that chat: 20:52 CEST the same day. Two helper runs were started from it. Their titles in the agent list do not match what the transcripts contain. Details are in the next section.

**15:14 — schedule.** You asked whether a site change could be prepared and published on 20 January 2027. The chat said the page can be edited on that date and that go-live is a merge to `main`. It also said a timer that far out might not wake the chat. No timer was created. Checked again on 13 December 2026: there is still no subscription waiting for 20 January 2027.

**15:16 — the job.** You were leaving GAIA and digital therapeutics, and pasted the Merz Therapeutics role: HEOR Project Manager, Frankfurt, hybrid, Global MACS HEOR & Pricing. The chat mapped what would have to change (hero, About, experience, tags, structured data) and what could stay (research, publications, talks, education). It asked for the two dates.

**15:21 — dates and a draft.** Last day at GAIA: last day of November. First day at Merz: 1 January. You asked for a draft to look at. Branch `cursor/merz-heor-draft-02a1`, commit `9672a55`, pull request #2. First version used Oct 2023–Nov 2026 and Jan 2027–present, and left December empty on purpose. The live site was left on GAIA.

**15:33 and 15:42 — looking at the first draft.** A browser check opened the draft on a local server and confirmed the Merz hero, the two experience dates, and that the hero text was not cut off, on a wide window and at about 390px. A 46-second screen recording of that same early page was reviewed and matched: Merz in the present, digital therapeutics in the past, footer line “Health economics · cognitive neuroscience.”, then a mobile pass with device tools. That recording is the first draft. The later rewrite removed that footer line and changed the hero lede. You then said you did not need a video, and that a text draft was enough. The full draft was pasted in the chat. You asked if it was a good page. The answer was that the dates were right and the writing repeated the same HTA sentence in the hero, About, and the Merz role.

**15:52 — ListenBrainz, shipped the same afternoon.** You asked to show what you are listening to, from `https://listenbrainz.org/user/gio_pap/`, and then to put it live immediately, separate from Merz. Pull request [#3](https://github.com/giorgio-pap/website-science/pull/3) merged at 15:58 CEST. The line was easy to miss, so you asked for a light-green rounded box and the ListenBrainz mark. Pull request [#4](https://github.com/giorgio-pap/website-science/pull/4) merged at 16:13 CEST. A screenshot job hung after the picture had already been saved; the browser process was stopped. Merz stayed on #2. The listening card was copied onto the draft later the same day (`729f9a4`, 19:16 CEST).

**19:15 — full January page.** You asked for the full revised page meant for 20 January. The chat pasted `index.html` as it stood then. That paste was the pre-rewrite Merz page, and it still had the inline analytics snippet from before the consent work.

**19:22 — legal list.** You pasted a review: Analytics without consent, Google Fonts, a missing Impressum and privacy page, and Merz’s own communications rules. The order of work you accepted was consent first, then fonts, then the imprint.

**19:43 — consent, then “live except Merz”.** A banner with Decline and Accept, policy at `/privacy.html`, short URL `/datenschutz.html`, footer link Datenschutz. Pull request [#5](https://github.com/giorgio-pap/website-science/pull/5) merged at 19:46 CEST. You had said to put all of this live except the Merz copy. At that point the policy still mentioned Google Fonts, and there was still no postal address.

**19:51 — Decline button.** In dark mode the Decline label sat on a white button and disappeared. Pull request [#6](https://github.com/giorgio-pap/website-science/pull/6) merged at 19:52 CEST. Decline became an outline button with ink-coloured text. Accept stayed a filled pill. The same colours were copied onto the draft (`b9f5c96`).

**19:54 — fonts.** You asked about the font request. Inter and Newsreader were saved under `fonts/` and the Google Fonts requests were removed. Pull request [#7](https://github.com/giorgio-pap/website-science/pull/7) merged at 19:56 CEST. Privacy text was updated to match. The draft was kept on the same files (`7aca3b9`).

**19:58 — editorial and accessibility.** You pasted a list: softer Broca wording, drop Consortia Care, British spelling, en-dash dates, “Defended 2024”, a real `og:image`, `og:url` aligned with the canonical URL, `h3` on role and degree titles, `aria-pressed` on the theme button, richer structured data. Pull request [#8](https://github.com/giorgio-pap/website-science/pull/8) merged at 20:00 CEST. The language-and-action card on the live site became: “A common idea is that language and action share one brain system. My work suggests they mostly don't: neighbouring parts of Broca's area do different jobs.” The draft received the same structural fixes (`5816ea9`), and the later rewrite softened that card again.

**20:03 — copy-paste of the Merz page.** You asked whether the Merz branch included the new shared changes, then asked for `index.html` and `styles.css` to copy. The chat pasted `index.html` and was interrupted before the stylesheet paste finished. The branch already had the stylesheet.

**20:12 — second review, and the address.** You pasted a longer review (missing Impressum, privacy nav hidden on small screens, thin privacy text, Analytics cookies left behind on Decline, faint-text contrast, a light flash before the theme script, theme colour, keyboard focus in the closed menu, Decline and Accept looking uneven) and asked whether to publish a home address. The first answer was to avoid a home address. You asked whether your parents’ address in Italy was all right, then confirmed you are reachable at Via Provinciale 28, 03011 Alatri (FR), Italy, and said to do the list on the live site and on the Merz draft.

Pull request [#9](https://github.com/giorgio-pap/website-science/pull/9) merged at 20:27 CEST. It added `impressum.html`, put the address on the privacy page, kept Datenschutz and Impressum in the nav on small screens (`nav--simple`), extended the privacy text (legal bases, EU–US Data Privacy Framework, withdrawal, restriction, portability), cleared `_ga` cookies on Decline, deepened `--ink-faint` and `--accent`, set the theme before paint, set the emerald `theme-color`, made Accept and Decline the same outline style, and took the closed mobile menu out of the tab order. The same commit is on the draft as `ba168e1`. You asked twice whether the non-Merz updates were actually live. After the merge, they were. The live hero was still GAIA.

**20:31 — the plain rewrite.** You pasted the copy the January page should use: the short hero, Contact instead of Get in touch, a narrative About, bullets under each job, grouped tags, Education instead of Curriculum, posters behind Show posters, and the sign-language card without a negation. At 20:39 you settled the open points: “whatever” on the workshop count (landed as “co-organised workshops”), negation out, “Europe, Asia and the US”, Merz bullets ok, and “i'm gonna check before going live.” Commit `6e3aeab` at 20:42 CEST rewrote the draft. It was not merged.

**20:45 — another full `index.html` paste**, from that rewrite.

**20:49 — line edits.** You asked for the GAIA sentence to name the apps (the paste at that moment named depression and insomnia), the present perfect “Since January 2027 I have been working…”, no full stop on the Aachen bullet, “PhD in” rather than an em dash, and the Erasmus year inside the BA. Commit `4d9d3fc` at 20:50 CEST did those, including the two condition names.

**20:52 — last message of the chat.** You wrote that depression and insomnia should not be named, because there were many more, and asked for something like “across indications.” Commit `ef21d50` at 20:52 CEST is the branch head:

- About: “For three years I worked at GAIA on apps across indications, looking at patient data and the evidence behind them.”
- Experience: “GAIA develops digital therapies, apps used across indications.”

No later commit has landed on `main` or on the draft. The live site checked on 13 December 2026 still serves the 30 September GAIA page.

---

## Chats checked

The agent list for this repository has four runs. This document is the fourth. The other three were read in full (the long ones via a structured pass over the transcript, then checked against the files).

| Chat | When (CEST) | What it actually did |
|---|---|---|
| [Website update preparation](https://cursor.com/agents/bc-f44068da-21f0-4769-8b16-c50eee8202a1) | 30 September, 15:14–20:52 | The whole September process above. Opened pull request #2 and merged #3 through #9. Last act: “across indications” on the draft only. |
| [Browser-test legal pages](https://cursor.com/agents/bc-006052bc-43a4-5142-83bb-f075dcfc3a11) | Started 30 September, 15:33. Platform status: error. | The saved transcript is a homepage check of the first Merz draft at `http://127.0.0.1:8765/`, desktop then about 390px. Hero, About tags, both jobs, and the footer were visible, with no cut-off text reported. It did not open Impressum, privacy, or the consent banner, and it was told not to toggle the theme. The transcript ends in a success summary. The run is marked error anyway, and the transcript does not say why. The same run id was also sent a “check the listening line” task that failed on a usage limit; that failure is in the parent chat, not in this transcript. |
| [Review draft walkthrough](https://cursor.com/agents/bc-6838f79d-4230-548c-bace-7be5ace378ce) | 30 September, 15:42 | Watched a 46-second recording of the first Merz draft. Confirmed Merz as current work, GAIA as Oct 2023–Nov 2026, the health-economics footer line, no broken text, and a mobile pass from about 00:20. Changed no files. That footer line is from the first draft, not from `ef21d50`. |

No other cloud-agent chat is attached to this repository. The June redesign and the June–August web edits have git history and pull request #1, and no transcript here.

---

## Pull requests

| # | Title | State | Merged (CEST) |
|---|---|---|---|
| [1](https://github.com/giorgio-pap/website-science/pull/1) | Modern minimalist redesign and the move to GitHub Pages | Merged | 16 June 2026, 10:31 |
| [2](https://github.com/giorgio-pap/website-science/pull/2) | Draft text for the move to Merz Therapeutics | Open draft | — |
| [3](https://github.com/giorgio-pap/website-science/pull/3) | ListenBrainz line under About | Merged | 30 September, 15:58 |
| [4](https://github.com/giorgio-pap/website-science/pull/4) | Green ListenBrainz card and the official mark | Merged | 30 September, 16:13 |
| [5](https://github.com/giorgio-pap/website-science/pull/5) | Consent banner and privacy page | Merged | 30 September, 19:46 |
| [6](https://github.com/giorgio-pap/website-science/pull/6) | Decline button contrast | Merged | 30 September, 19:52 |
| [7](https://github.com/giorgio-pap/website-science/pull/7) | Self-hosted Inter and Newsreader | Merged | 30 September, 19:56 |
| [8](https://github.com/giorgio-pap/website-science/pull/8) | Editorial, date, and accessibility fixes | Merged | 30 September, 20:00 |
| [9](https://github.com/giorgio-pap/website-science/pull/9) | Impressum, privacy, consent, contrast | Merged | 30 September, 20:27 |

Pull request #2’s own commits, after it was branched, are the Merz text plus a copy of each live fix so the draft would not fall behind:

| Commit | When (CEST) | What |
|---|---|---|
| `9672a55` | 30 Sep, 15:22 | First Merz draft. |
| `7fea639` | 30 Sep, 15:48 | Tighter hero and About; overlapping HEOR tags merged. |
| `729f9a4` | 30 Sep, 19:16 | ListenBrainz card brought onto the draft. |
| `245ff28` | 30 Sep, 19:45 | Consent banner and privacy page on the draft. |
| `b9f5c96` | 30 Sep, 19:52 | Same consent-button colours as live. |
| `7aca3b9` | 30 Sep, 19:56 | Same self-hosted fonts as live. |
| `5816ea9` | 30 Sep, 20:00 | Editorial and accessibility fixes on the draft. |
| `ba168e1` | 30 Sep, 20:18 | Impressum and the legal/contrast pass. |
| `6e3aeab` | 30 Sep, 20:42 | Plain-language rewrite of the January page. |
| `4d9d3fc` | 30 Sep, 20:50 | About, Aachen, and Education line edits. |
| `ef21d50` | 30 Sep, 20:52 | “Apps across indications.” Branch head. |

Shared files on the draft (`styles.css`, `main.js`, `privacy.html`, `impressum.html`, `sitemap.xml`, `404.html`) match the live legal and chrome work. `index.html` is the Merz page.

---

## Still open

1. **Publish step.** Pull request #2 is the January page. Merging it to `main` is what GitHub Pages will deploy. You asked to read it first. Nothing in the chats merges it on 20 January by itself.
2. **The live page is behind the job dates.** It still says you work at GAIA and dates that role “Oct 2023–present”. Your last day there was the end of November 2026.
3. **Merz communications.** The September chat flagged the employer’s social and communications rules and stopped there. There is no later note that anyone at Merz cleared the public wording.
4. **Stylesheet paste.** The request to paste `styles.css` in the chat was interrupted. The file is on the branch; it was never pasted in full.
5. **Browser-run error.** The homepage check reported no layout problems and the platform still marks that run as an error, without a reason in the transcript.
6. **README.** It still tells the June migration story and points at `giorgio-p-gaia/webistes`. The site it describes has been live since 16 June 2026.
7. **Preview of the final wording.** The 30 September screenshots and the 46-second recording show the first Merz draft, the one with the longer hero and the footer line. They do not show `ef21d50`.

---

## Publishing the January page later

When you have read the draft and want it public:

1. Read `index.html` on `cursor/merz-heor-draft-02a1` (or the “Current January draft” section above, which was copied from that file on 13 December 2026).
2. Decide the Merz communications point before the employer name is on the public site.
3. Merge pull request #2 into `main`. Pages deploys on that push. No separate build.
4. Open the live homepage, the privacy page, and the Impressum, and confirm the hero, the two dates, and the consent banner.

Until that merge, the public site keeps the GAIA page from 30 September.
