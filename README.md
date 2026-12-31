# Cleaning Snacks

Bite-sized cleaning tasks through the day, and one bigger one at 8pm. For people who hate cleaning but want a tidier space.

**Try it:** https://slicesofpai.com/projects/cleaning-snacks/

## Run it

Open `index.html` in a browser. There's nothing to install or build.

To put your fork online, turn on GitHub Pages: **Settings → Pages → Deploy from a branch → main**.

## Make it yours

Everything is in the script at the bottom of `index.html`:

| Change | Where |
|---|---|
| Small tasks: name, room, minutes | `TASKS` |
| Bigger evening tasks | `LONG` |
| When the evening task appears (24-hour clock) | `EVENING` |
| Starting daily goal and longest task | `goal` and `max` in `let s` |

Give each task a different name, because the name is how progress is saved.

Progress stays in the visitor's browser. There's no account, server or tracking.

## Get it as a phone widget

This repo is the web version. Home Screen widgets made with Claude can't be shared directly, so make your own: paste this into the Claude app and fill in the last line. To start with the same tasks, attach `index.html` and add "use the tasks in this file".

```text
Make me a Home Screen widget called Cleaning Snacks. Show me one small, practical cleaning task at a time, with the room and how long it takes (about 2–5 minutes), like "Wipe the stovetop · Kitchen · 2 min".

Give me a Done button, a shuffle button to swap the task, and a tracker toward a goal of 4 a day. Rotate through about 40 tasks so it doesn't get repetitive, and reset every night at midnight.

Around 8pm, switch to one longer task for the evening.

My home has: [rooms, pets, kids, anything to skip]
```

Home Screen widgets are in beta. You'll need a paid Claude plan (Pro or up) and iOS 26.4+ or Android 12+.

## License

[MIT](LICENSE)
