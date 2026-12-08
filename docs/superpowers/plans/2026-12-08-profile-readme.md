# Profile README Polish Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Polish the existing profile README and add live animations (twinkling banner, typing line, streak card, contribution snake).

**Architecture:** Static markdown/HTML in `README.md` that pulls hosted SVGs. A daily GitHub Actions workflow builds the snake SVGs onto an `output` branch, and the README links to their raw URLs.

**Tech Stack:** GitHub-flavored markdown, capsule-render, readme-typing-svg, streak-stats (demolab), shields.io, Platane/snk, crazy-max/ghaction-github-pages.

**Spec:** `docs/superpowers/specs/2026-12-08-profile-readme-design.md`

## Global Constraints

- Title stays exactly "QA Automation Engineer". QA is the career and the dev background is the edge; building apps is a hobby. Don't name the employer.
- Brand colors: `185FA5` (blue) and `1D9E75` (green), the same as the current banner.
- GitHub user: `kibinzxc`. Repo: `kibinzxc/kibinzxc`. Default branch: `main`.
- No project showcase, no top-languages card, no github-readme-stats card.
- Keep the core-expertise grid, the skill tags, the LinkedIn badge (`https://www.linkedin.com/in/kdalmirante`) and the footer wave as they are now.

## Review Focus

- Dark-mode viewers: the snake must use its dark SVG, and the streak card must stay readable. Use `<picture>` with `prefers-color-scheme` for the snake and `theme=transparent` for the streak card.
- Before the first workflow run, the snake URL returns 404 and shows a broken image. Document "run the workflow once" in the handoff. Don't work around it.
- Mobile width: the typing SVG must not be wider than 600px.
- Every external image URL must return HTTP 200 (Task 2, Step 2).

---

### Task 1: Snake workflow

**Files:**
- Create: `.github/workflows/snake.yml`

**Interfaces:**
- Produces: `https://raw.githubusercontent.com/kibinzxc/kibinzxc/output/github-snake.svg` and `.../output/github-snake-dark.svg`

- [ ] **Step 1: Write the workflow.** It triggers on `schedule: cron "0 0 * * *"`, `workflow_dispatch`, and `push` to `main`. Set `permissions: contents: write`. Steps:
  - `Platane/snk/svg-only@v3` with `github_user_name: ${{ github.repository_owner }}` and outputs `dist/github-snake.svg` and `dist/github-snake-dark.svg?palette=github-dark`.
  - `crazy-max/ghaction-github-pages@v5` with `target_branch: output` and `build_dir: dist`, plus env `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`.
- [ ] **Step 2: Verify that the YAML parses.** Run `python -c "import yaml,sys;yaml.safe_load(open('.github/workflows/snake.yml'))"`. Expected: no output, exit code 0.
- [ ] **Step 3: Commit** with the message `ci: add contribution snake workflow`.

### Task 2: README rewrite

**Files:**
- Modify: `README.md` (full rewrite, keeping the sections named in Global Constraints)

**Interfaces:**
- Consumes: the snake URLs from Task 1.

- [ ] **Step 1: Rewrite `README.md` in the spec's order:**
  1. Banner: the current capsule URL plus `&animation=twinkling`.
  2. Typing SVG: `https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&color=1D9E75&center=true&vCenter=true&width=500&lines=QA+Automation+Engineer;with+a+developer%27s+background;tests+built+like+production+code;Playwright+%C2%B7+Pytest+%C2%B7+CI+on+every+deploy`.
  3. Intro, verbatim: "QA automation engineer with a full-stack dev background. I read the code before I test it, and I write test suites the way developers write software: maintainable, reviewed and running in CI. Building apps is my side hobby."
  4. Two labeled badge rows, both `for-the-badge`:
     - Testing: Playwright, Pytest, Postman, GitHub Actions, Sentry, Jam.
     - Dev background: TypeScript, JavaScript, Python, React, Flask, Supabase, PostgreSQL.
  5. The test-report code block, verbatim checks: `automates E2E flows with Playwright + TypeScript`, `validates APIs and contracts`, `runs every suite in CI on deploy`, `reads the source before writing the test`, `builds full-stack apps for fun`, ending `5 passed`.
  6. The expertise grid, unchanged.
  7. The skill tags, unchanged.
  8. Streak card: `https://streak-stats.demolab.com?user=kibinzxc&theme=transparent&hide_border=true&ring=1D9E75&fire=185FA5&currStreakLabel=1D9E75`.
  9. The snake, inside `<picture>` with a dark `<source>`.
  10. Connect, then the footer, both unchanged.
- [ ] **Step 2: Verify that every image URL returns 200.** Extract each `https://` URL from `src=`, `srcset=` and `![](...)` and run `curl -s -o /dev/null -w "%{http_code}"` on it. Expected: every URL returns 200, except the two snake URLs, which return 404 until the workflow has run.
- [ ] **Step 3: Commit** with the message `docs: polish profile README with live animations`, together with the spec and this plan.
