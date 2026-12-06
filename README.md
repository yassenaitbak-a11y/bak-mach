# Daylight To-do List

A small, responsive to-do application that keeps your list in your browser using `localStorage`. No account, server, or external library is required.

## Run it

Open `index.html` in a modern browser, or serve this folder locally (for example, `python -m http.server 8000`) and visit `http://localhost:8000`.

## Features

- Add tasks with an optional due date and priority.
- Mark tasks complete, edit them, or delete them.
- Filter between all, in-progress, and completed tasks.
- Search tasks and clear completed tasks.
- Daily progress summary and responsive layout for phones and desktops.
- Tasks persist in this browser on this device using the `daylight-tasks-v1` localStorage key.

## Notes

The data is stored locally in the browser. It is not synced between devices or browsers. Clearing browser site data will remove saved tasks. The app does not send task data to a server.
