# Java Swing exam revision

An interactive revision page for the Java Swing labs of the Human-Computer Interaction module (L3, University of Algiers 1).

**[Open the page](https://wafa-lgtm.github.io/swing-exam-revision/)**

![Home screen with progress for each lab](docs/screenshots/home.png)

## The problem

Re-reading lab code feels like revision, but it does not show what you can write or explain in the exam. This page makes you recall, order and complete the code, then brings back what you got wrong.

## Who it is for

Third-year students preparing the Swing lab exam.

## Features

- Lessons for each lab, with memory hooks
- Flashcards, multiple choice and matching exercises
- Fill-the-gaps code and put-the-steps-in-order exercises
- A review pile, and a mixed final quiz that repeats your mistakes until you get them right
- Works offline and installs to the home screen

![Multiple-choice questions in Lab 2.2](docs/screenshots/quiz.png)

## Technologies and structure

HTML, CSS and JavaScript, with no framework or build step.

| File | Role |
|---|---|
| `index.html` | The whole page: lab content, exercises, quiz logic and styles |
| `sw.js` | Offline cache. It loads the newest page when online and the saved copy when offline |
| `manifest.webmanifest` | Lets the page be installed |

Exercises are built from data, and answers are shuffled each time. Progress is saved in the browser.

## Run it locally

Download the repository and open `index.html`. Offline mode needs a local server:

```bash
python3 -m http.server 8000
```

## Testing and known limitations

- There are no automated tests. The page was opened in Chromium at desktop and phone sizes, without errors.
- It does not compile Java. Test your code in a real IDE too.
- It covers these labs only, and progress stays in one browser.

## Development

Built with AI assistance (Claude).
