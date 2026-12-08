# Profile README refresh: design

**Intent.** Make the GitHub profile look good and memorable to recruiters and engineers. It should also stand out from other QA profiles by showing that Kevin builds software, not only tests it. His automation repos and most of his app repos are private.

**Goals**
- Keep the title **QA Automation Engineer**. QA is the career. The dev background is what makes him a stronger QA ("tests like a developer"), and building apps is a hobby.
- A short intro and clear contact links near the top, for recruiters.
- Something QA-specific and fun, for engineers: a test-report block styled like Playwright output.
- Live movement: an animated banner, a typing line, and a contribution snake.

**Non-goals.** A project showcase section (Kevin wants to polish what's there, not add projects). A top-languages card, because the public repos are mostly PHP school projects and the card would mislead. An SDET title, which Kevin turned down.

**Approaches considered**
1. Polish only. Safe, but looks like many other profiles.
2. Polish plus a QA twist (typing line, Playwright-style test report).
3. **Chosen:** option 2 plus live animations, built on a GitHub Actions workflow.

**Layout, top to bottom**
1. Animated capsule-render banner with the title "QA Automation Engineer" and a `twinkling` animation. It keeps the current colors.
2. Typing SVG that alternates between dev and QA lines, for example "I build the app → then I try to break it" and "Playwright · Pytest · CI on every deploy".
3. A two-line intro (drafted by me, for Kevin to edit) along the lines of "QA automation engineer who also ships full-stack apps". No employer named.
4. Badges in two labeled rows:
   - Testing: Playwright, Pytest, Postman, GitHub Actions, Sentry, Jam.
   - Building: TypeScript, JavaScript, Python, React, Vite, Tailwind, Flask, Supabase, PostgreSQL.
5. The test-report block, mixing QA checks and dev checks, for example "✓ ships full-stack apps in TypeScript + Python".
6. The existing core-expertise grid, kept as it is.
7. The existing skill tags.
8. A streak stats card (streak-stats.demolab.com).
9. The contribution snake, with separate light and dark versions.
10. Connect: LinkedIn. The footer wave stays.

**Live parts**
- `.github/workflows/snake.yml` runs Platane/snk daily and on manual trigger. It writes SVGs to an `output` branch, and the README points at the raw URLs.
- The streak card and typing SVG are hosted services and need no setup.

**What Kevin needs to do**
- Turn on "Include private contributions on my profile" in GitHub settings.
- Push to GitHub, then run the snake workflow once by hand (Actions → Run workflow).

**My calls**
- I'm not using the github-readme-stats public instance. It's often rate-limited and then shows a broken image.
- I'm not adding "auto-updating sections" beyond the snake, because there's no blog or feed to pull from.

## Revision (2026-12-08, second pass)

- The contribution snake and its workflow are removed. Kevin finds the snake too common.
- The static test-report block becomes `assets/test-run.svg`, an animated Playwright-style run that loops every 10s. It is pure CSS inside the SVG and served from the repo, so GitHub's image proxy can't time out on it. When the viewer has reduced motion turned on, it shows the finished run.
- The eight gray skill tags are gone. Two of them consistently failed to load through GitHub's image proxy (504). Their content now appears as a line of small text in each core-expertise card.
- LinkedIn moves up under the intro, and the separate Connect section goes away.
