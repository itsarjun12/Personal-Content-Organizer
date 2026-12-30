# StudioOS — Content, Learnings & H·S·Sc·F Blueprint System

**StudioOS** is a lightweight, single-file web app built for content creators to organize video ideas, scripts, typography, and creator learnings in one place—with built-in reminders and a signature 4-zone system so you never waste time wondering where to write your hooks, strategy, script, or fonts.

**Live App:** `https://[your-username].github.io/[your-repo-name]/`

## Why Use StudioOS?

Most creators scatter their workflow across random notes apps, docs, and spreadsheets—losing great hooks, forgetting which font pairing they used, or letting useful learnings sit unread. StudioOS solves this by giving every content piece four color-coded, one-click stations (**H · S · Sc · F**) alongside a searchable Learnings Vault and an in-app notification scheduler.

## The 4-Zone H·S·Sc·F System

Every content project in your pipeline is split into four unmistakable stations. Mini **H · S · Sc · F** pills on each project card light up as you fill them in, so you can see what is missing at a glance and click straight into that station.

| Station | Code | Focus | What You Can Do Inside |
| :--- | :---: | :--- | :--- |
| **01 · Hooks** | `H` | 3-second openers | Draft multiple hook variations, tag angles (Proof-First, Contrarian, Curiosity, Outcome, Story, Visual Proof), check live word count and speak time, star your **Winning Hook**, and log the 3-second visual opener. |
| **02 · Strategy** | `S` | Angle & CTA | Define target audience, content pillar, core big idea, retention/pacing pattern, call-to-action, and attach relevant notes directly from your Learnings Vault. |
| **03 · Script** | `Sc` | Spoken + B-roll | Write spoken lines side-by-side with timestamped B-roll/visual cues, track live word count and estimated duration (~140 WPM), and pull your Winning Hook into the top of the script in one click. |
| **04 · Fonts** | `F` | Type & preview | Pair live Google Fonts for headlines and captions, pick a highlight hex color, switch preview surfaces (Dark, Ice-White Graph Grid, Warm Paper), inspect a live **9:16 preview**, and save reusable presets to your Font Vault. |

## Key Features

- **Content Pipeline:** Organize Reels, YouTube Videos, Shorts, LinkedIn Posts, Carousels, and Podcasts by status (`Idea`, `Scripting`, `Filming`, `Editing`, `Published`) with instant search and one-click blueprint copy.
- **Global Quick-Finder (`/`):** Press `/` anywhere in the app to jump straight to `hooks`, `strategy`, `script`, `fonts`, any content project, or any saved learning.
- **Learnings Vault:** Capture frameworks, retention insights, and design takeaways by category (`Hooks`, `Strategy`, `Storytelling`, `Typography & Design`, `Mindset`), pin top notes, and link them directly to any active project.
- **Smart Reminders & In-App Alerts:** Schedule notifications with a custom date/time or quick chips (`+10 sec`, `+1 min`, `+15 min`, `+1 hour`, `Tomorrow`). Alerts fire right inside the app with a toast banner, synthesized sound chime (toggleable), snooze (`+5m`), optional browser OS notifications, and a direct **Open Station** jump button. Use **Test Alert in 5s** from the bell menu or Reminders tab to try it immediately.
- **Font Vault:** Store your go-to typography pairings and apply them to any active content piece with one click.
- **Private & Local-First:** No login or backend required—your data stays in your browser via `localStorage`, with built-in **Export / Import Backup (`.json`)** to save or move your workspace across devices.

## How to Use It (60-Second Workflow)

1. **Create a Content Piece:** Open **Studio** and click **+ New Content** (or explore the pre-loaded sample blueprints).
2. **Work Through H → S → Sc → F:** Write 2–3 hooks in `01 Hooks`, star the winner, lock in your angle and CTA in `02 Strategy`, pull your hook into `03 Script`, and preview your caption typography in `04 Fonts`.
3. **Save What You Learn:** Whenever you spot a great hook pattern or editing trick, save it in **Learnings** and click **Link to Active** to apply it to your current project.
4. **Set a Reminder:** Click **Set Alert** on any project (or open **Reminders**) to get notified when it is time to script, film, or post.
5. **Back Up Anytime:** Click the download icon in the top bar to export a `.json` backup of your entire workspace.

## Hosting on GitHub Pages

StudioOS is a single self-contained HTML file with zero build steps.

1. Upload `creator_os.html` to your GitHub repository and rename it to `index.html`.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your `main` branch and `/ (root)` folder, and click **Save**.
4. Visit your live site at `https://[your-username].github.io/[your-repo-name]/`.

## Built With

- **HTML5 & Vanilla JavaScript** (single-file architecture, no build step)
- **Tailwind CSS** (responsive UI styling)
- **Lucide Icons** & **Google Fonts** (live typography previews)
- **Web Audio API & LocalStorage** (in-app alert chimes and local persistence)

## Notes & Privacy

- All data is stored locally in your browser (`localStorage`). Clearing browser site data will reset your workspace unless you export a `.json` backup first.
- In-app notifications work while the tab is open; enabling **OS Alerts** in the Reminders tab allows browser-level popups when supported by your browser.
