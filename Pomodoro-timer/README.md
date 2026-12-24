# Pomodoro Timer

A simple focus timer I made while learning HTML, CSS, and vanilla JavaScript. I wanted something small that could help me stay focused without installing anything.

## Features

- 25-minute focus session.
- 5-minute short break.
- 15-minute long break.
- Start, pause, and reset.
- Counts completed focus sessions.
- Beep when the timer reaches zero.
- Shows the remaining time in the browser tab title.

## Run it

No install is needed. Clone the repository and open `index.html` in a browser.

```bash
git clone https://github.com/tarhouni-hamza/Pomodoro-timer.git
cd Pomodoro-timer
```

## Files

```text
index.html
style.css
script.js
```

## What I learned

- Selecting and updating elements with the DOM.
- Using `setInterval` and `clearInterval`.
- Tracking whether a timer is running.

## Things to improve

- Use an absolute end time so the timer does not drift when the browser tab is inactive.
- Save completed sessions with `localStorage`.
- Let users choose their own durations.
- Move automatically from a focus session to a break.
