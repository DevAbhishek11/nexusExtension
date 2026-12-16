# NexTab

A Chrome extension that replaces the new tab page with a dashboard you can arrange yourself.

## What it does

- **At a glance:** clock, world clock, weather and a daily quote
- **Search and links:** Google, Bing, DuckDuckGo, Brave or Yahoo, quick links you can drag into order, and a command palette (Ctrl+K)
- **Getting things done:** to-do list, notes, reminders, Pomodoro timer, countdowns and a habit tracker
- **Looks:** light, dark and automatic themes, wallpapers, fonts and a clean mode that hides every widget
- **Your data:** settings are kept in the browser, and can be exported and imported

## Built with

React, TypeScript, Vite and Tailwind CSS, on Chrome's Manifest V3. The extension is in `artifacts/newtab-extension`.

## Install it in Chrome

You need Node.js 24 and pnpm.

```bash
pnpm install
PORT=5173 BASE_PATH=/ pnpm --filter @workspace/newtab-extension run build
```

Open `chrome://extensions`, turn on Developer mode, choose **Load unpacked** and pick `artifacts/newtab-extension/dist/public`.

On Windows, run the commands in Git Bash.

---

Made by [Abhishek Prajapati](https://www.devabhi.site), freelance web and app developer.
