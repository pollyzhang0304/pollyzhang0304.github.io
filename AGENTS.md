# AGENTS.md — rules for working on this portfolio

This folder is Qingqing (Polly) Zhang's personal portfolio site (planned for GitHub Pages at `pollyzhang0304.github.io`). Any agent editing it follows these rules.

## 1. Never publish

"Publish" means anything that leaves this machine: `git push`, GitHub Pages, artifact or paste services, deploy previews, or putting the content in a request to an outside service.

- **Phone number.** It is on the PDF CVs but never goes on the site or in any committed file.
- **Home address or any location more precise than "New York (Open to Relocation)".**
- **The source CVs (`cv-da.pdf`, `cv-pm.pdf`)** and anything in `private/`. These stay local. Keep them out of git with `.gitignore` before the first commit.
- **Secrets**: API keys, tokens, `.env` files, credentials and account logins.
- **Facts not in the CVs.** No invented metrics, titles, employers, dates, testimonials or skills. If a number or claim is not in a CV or not confirmed by Polly, it does not go on the page.
- **Confidential employer details** beyond what the CVs already state (internal tool names, unreleased products, non-public figures).
- **Content that suggests an endorsement** from an employer or client (Lenovo, 11:11 Media, See.me, Van Cleef & Arpels). Names may appear as plain text; no logos, brand colors or "partnered with" claims beyond the CV wording.

## 2. Ask Polly first

- Before any `git init`, commit, push, or turning on GitHub Pages. **Nothing is pushed until Polly says so.**
- Before showing the email address anywhere new, or adding any other contact channel.
- When the two CVs disagree (titles, numbers, dates): show the version Polly confirms; until then, flag it in the handover.
- Before rewording a bullet so that its meaning, scope or number changes. Tightening the wording is fine; changing a claim is not.
- Before deleting or overwriting a file Polly made (CVs, photos, anything in `private/`).
- Before adding third-party scripts, analytics, trackers, cookies or embeds. Web fonts from Google Fonts are already in use; anything else needs a yes.
- Before adding a photo, résumé download or any file Polly has not supplied.

## 3. Style

**Voice**
- First person ("I") only in the hero tagline, Summary and Contact; bullets start with a strong verb ("Built", "Owned", "Cut").
- Positioning: a data analyst with a strong analytics foundation who is also keen on building products, especially AI products. Data and product get equal weight in the hero.
- Lead with the outcome and the number, then how. Keep numbers exactly as the CV states them (`~$10M`, `5X`, `31M+`).
- American English. No buzzword filler ("passionate", "synergy", "rockstar"). No emoji in content.

**Content structure**
- Section order matches the CVs: Summary → Education → Skills → Experience → Projects, then Contact.
- One merged profile: every experience, project and skill from both CVs, duplicates merged into a single bullet that keeps the details of both.
- Each bullet is tagged `data`, `product` or both, so the "lens" switch can highlight it.

**Visual design**
- Palette (CSS variables in `index.html`): Ink `#14110F`, Bone `#F2ECE1`, Signal Orange `#FF5A1F`, Ultramarine `#2B2BE0`, Lime `#D7F25C`. Orange = product, Ultramarine = data, Lime = highlights only.
- Type: Bricolage Grotesque for display and body, JetBrains Mono for labels, numbers and metadata.
- Layout: bento grid of tiles; sticky pill navigation; every section reachable in one click or via number keys `1`–`6`.
- Motion is playful but short (under 700 ms), and is turned off under `prefers-reduced-motion`.
- Accessibility: text contrast at least WCAG AA, visible focus rings, semantic headings, alt text on every image, works with keyboard only.
- No build step: plain HTML, CSS and JS in one file unless there is a clear reason to split.
