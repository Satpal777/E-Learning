# E-Learning

A responsive landing page for a programming course catalog. It introduces C/C++, MySQL, Python, and Java with illustrated cards, an animated title, and a contact section.

## Preview

[Desktop screenshot](screenshots/desktop.jpg) · [Mobile screenshot](screenshots/mobile.jpg)

[![Desktop view of the E-Learning page with course cards, a map, and a feedback form](screenshots/desktop.jpg)](screenshots/desktop.jpg)

## Run locally

Open `index.html` in a browser, or run the following command from the repository root with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost on port 8000](http://127.0.0.1:8000/). Keep the `assets/` directory beside `index.html` so the illustrations and map load. The page fetches Tailwind CSS from unpkg and needs an internet connection for styling.

## Scope

The title animation runs in JavaScript. The statistics are sample values, and the login, sign-up, library, and feedback controls are visual placeholders. The page has no backend and does not save submissions.
