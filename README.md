# Planit 🗓️

> **Vibe coded** — built with vibes, prompts, and good energy. No framework. No build step. Just HTML, a calendar lib, and a share link.

**Planit** is a lightweight, shareable planner. Drop activities into a calendar, customize them with emojis and colors, then send a single link to your crew — they can tweak the plan and reshare their own version. No account. No database. No backend.

---

## ✨ Features

- **Calendar view** powered by [FullCalendar](https://fullcalendar.io/)
- **Click & drag** to create activities directly on the grid
- **Custom activities** — set a title, emoji, notes, time range, and color for each event
- **Day picker** — show only the days you need (Mon → Sun toggles)
- **Time range control** — narrow the visible hours to fit your schedule
- **Drag & drop + resize** — move and adjust events natively
- **Share via link** — the entire plan is compressed and encoded in the URL using [fflate](https://github.com/101arrowz/fflate) (deflate level 9), with an optimized compact JSON format — ~50–60% smaller than a naive approach
- **Fully editable by anyone** — recipients open the link, modify the plan, and can reshare their own version
- **Zero backend** — works as a single static HTML file, no server needed

---

## 🚀 Getting Started

No install required. Just open the file.

```bash
# Clone the repo
git clone https://github.com/DRmatteo74/planit.git

# Open in your browser
open index.html
```

Or visit the live demo on **GitHub Pages**:

```
https://drmatteo74.github.io/planit/
```

---

## 🛠️ Tech Stack

| Layer        | Tool                                                                        |
| ------------ | --------------------------------------------------------------------------- |
| Styling      | [Tailwind CSS](https://tailwindcss.com/) via CDN                            |
| Calendar     | [FullCalendar 6](https://fullcalendar.io/) via unpkg                        |
| Emoji picker | [emoji-picker-element](https://github.com/nolanlawson/emoji-picker-element) |
| Compression  | [fflate](https://github.com/101arrowz/fflate)                               |
| Hosting      | GitHub Pages (free, static)                                                 |
| Backend      | None 🙅                                                                     |

---

## 📦 Deployment

1. Fork or clone this repo
2. Push to a **public** GitHub repository
3. Go to **Settings → Pages → Source: main / root → Save**
4. Your app will be live at `https://your-username.github.io/planit/`

---

## 🎨 How It Works

1. **Pick your days** using the day toggles in the top bar
2. **Set the time range** you want to display
3. **Click and drag** on the calendar to create a new activity
4. **Customize** the title, emoji, notes, color and time
5. Hit **Share** — copy the link and send it to your crew
6. They open it, rearrange everything, and reshare their version

The state (all events, days, time range) is serialized to a compact JSON format, compressed with fflate (deflate), encoded in base64url, and stored in the URL hash. No data ever leaves the browser.

---

## 🤖 Vibe Coding Disclaimer

This project was **entirely vibe coded** — meaning it was built through iterative AI-assisted prompting, with no manual architecture planning. The goal was to go from idea to deployed app as fast as possible, guided by vibes and instant feedback.

---

## 📄 License

MIT — do whatever you want with it.
