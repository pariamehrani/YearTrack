# YearTrack — Annual Resolution & Gantt Planner

**YearTrack** is a lightweight, offline-ready Progressive Web App (PWA) designed to turn broad yearly resolutions and family goals into visual Gantt timelines and focused monthly action plans.

## Features
- **Yearly Directions & Sub-Steps:** Organize high-level yearly themes and break them down into concrete action steps with automatic progress roll-ups.
- **Monthly Focus Picker:** Select whole yearly resolutions or individual sub-steps to focus on for the current month while keeping parent context visible.
- **Overall & Individual Gantt Charts:** View every category and family member together in color-coded swimlanes, or filter down to a single person or life area.
- **Flexible Scheduling:** Supports unscheduled yearly directions, deadline-only milestone diamonds, start-to-end date bars, and auto-shifting chained tasks.
- **Clean Markdown (`.md`) Import & Export:** Write simple bullet lists in plain Markdown and manage colors, dates, and progress visually inside the app.
- **100% Private Local Storage:** All personal data is stored locally in your device's browser (`localStorage`) and never uploaded to a server.

## How to Install on iPhone (No App Store Required)
1. Enable **GitHub Pages** in this repository under **Settings → Pages** (Branch: `main`, Folder: `/ (root)`).
2. Open the published GitHub Pages URL in **Safari** on your iPhone.
3. Tap the **Share** button at the bottom of Safari and select **Add to Home Screen**.
4. Launch **YearTrack** from your Home Screen for a full-screen, offline-capable experience with its custom icon.

## Markdown Input Format
You only need to write category headings (`#`), top-level goals (`-`), and optional indented sub-steps (`  -`):

```markdown
# Professional
- Launch New Portfolio
  - Audit past projects
  - Write 3 case studies
  - Publish live site

# Personal
- Plan Family Summer Trip
  - Book flight tickets
  - Reserve accommodations
```

When you export your `.md` file from the app, your visual settings (colors, deadlines, dependencies, and monthly selections) are preserved automatically in a hidden metadata footer so you can re-import anytime without losing progress.


**important note**: this app is not for any type of commercial use at any time. 
