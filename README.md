# SkillBridge AI

A web app that helps college students find the skills they need for internships and jobs. It runs entirely in the browser. No backend, no sign-up.

## Features

- **Career roadmap**: staged skill path (foundations to interview-ready) for 7 target roles.
- **Skill gap analyzer**: readiness score and the highest-priority gaps.
- **Resume skill matcher**: paste your resume and see which role skills it shows. Matching happens on your device.
- **Career recommendations**: roles ranked by how well your current skills fit. Optional advice from Gemini.
- **30-day learning planner**: one task per day built from your top gaps.
- **Rewards and certificate finder**: XP, levels, streaks and badges, plus a catalog of free courses and certificates matched to your gaps. Save them and mark them as earned.
- **Progress dashboard**: readiness, level, streak and plan progress.
- **Mobile-friendly** with dark and light mode.

## Tech stack

HTML, CSS, JavaScript, Gemini API (optional), GitHub, GitHub Pages.

## Run locally

Open `index.html` in a browser.

## Deploy on GitHub Pages

1. Push these files to the `main` branch of the `SkillBridge-AI` repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. Your site will be at `https://<your-username>.github.io/SkillBridge-AI/`.

## Gemini (optional)

On the Home tab, open "Optional: get advice from Gemini" and paste your own API key. It is stored only in your browser's local storage. Never commit a key to the repo.

## Keeping the certificate list current

The catalog is the `C` array in `index.html`. Free offers and certificate terms change, so check each provider's site and update the entries from time to time.

## Data and privacy

Progress, theme and optional API key are saved in your browser's local storage only.

## License

[MIT](LICENSE)
