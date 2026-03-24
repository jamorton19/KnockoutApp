# Task Manager — Knockout.js

A simple task manager built with [Knockout.js](https://knockoutjs.com/) to demonstrate observable data binding, computed properties, and declarative UI updates.

## Getting Started

Open `index.html` in any browser. No build step or server required — Knockout.js loads from a CDN.

## Features

- Add, complete, and delete tasks
- Filter by All / Active / Done
- Live counters for total, remaining, and completed tasks

## Knockout Concepts Used

| Concept | Example in app |
|---|---|
| `ko.observable` | Task title, done state, filter selection |
| `ko.observableArray` | Task list with automatic UI sync on add/remove |
| `ko.computed` | Filtered task list, stat counters |
| Declarative bindings | `textInput`, `foreach`, `checked`, `click`, `css`, `visible` |
