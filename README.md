# Quiz CLI

An interactive command-line quiz game for learning JavaScript and programming fundamentals. This repository contains a Node.js ES Modules project located in `test-app/` that demonstrates user input handling, file I/O, classes/OOP, async/await, and terminal color formatting without external dependencies.

## Table of Contents
- Project Overview
- Setup Instructions
- Usage Examples
- File Structure
- Additional Notes
- License

## Project Overview

Quiz CLI is a simple, dependency-free Node.js application that runs in your terminal and helps you practice core programming topics. It showcases:

- ES Modules (import/export) with Node.js
- Async/await, Promises, and file system I/O
- User input via the built-in readline module
- ANSI-based colorized output (no external libraries)
- Object-oriented design with a Quiz class
- Clean separation of concerns (input, colors, quiz logic, data)

You can choose a category (JavaScript Basics, Node.js Fundamentals, General Programming), select how many questions to answer, see a progress bar, receive instant feedback with explanations, and review incorrect answers at the end. The game loops until you decide to quit.

## Setup Instructions

Prerequisites:
- Node.js >= 18.0.0
- A terminal that supports ANSI colors

Steps:
1) Clone this repository
2) Change into the application directory:
   cd test-app
3) Verify Node.js version:
   node -v
4) Run the quiz (no install step required; there are no external dependencies):
   - Using npm script: npm start
   - Or directly: node index.js

Tip (Unix-like systems): Because index.js has a shebang, you can also make it executable and run it directly:
   chmod +x index.js
   ./index.js

## Usage Examples

Basic run:
1) cd test-app
2) npm start

What you’ll see:
- A banner with the app name
- A prompt: "Choose a category:" (e.g., JavaScript Basics)
- A prompt: "How many questions?" (All, 3, or 5 depending on availability)
- A progress bar and numbered options for each question
- Immediate feedback (✓ Correct! or ✗ Incorrect!) with explanations when provided
- A results summary with your score and a review list of any missed questions
- A prompt to play again (y/n)

Example session flow:
- Choose category: JavaScript Basics
- Choose: 3 questions
- Answer questions by typing 1–4
- Review results and choose whether to play again

## File Structure

Repository layout (key files only):

- test-app/
  - index.js                # Entry point, main loop, loads data and orchestrates the quiz
  - package.json            # Project metadata (type: module, scripts, engines)
  - data/
    - questions.json        # All categories and questions
  - src/
    - colors.js             # ANSI color helpers (red, green, yellow, info, success, etc.)
    - input.js              # Readline utilities: createInterface, prompt, select, confirm, pressEnter
    - quiz.js               # Quiz class, question flow, progress bar, results output

Note: macOS metadata files like `__MACOSX/` and `.DS_Store` are present from an archive but are not used by the application.

## Additional Notes

Customizing questions:
- Edit test-app/data/questions.json
- Structure:
  {
    "categories": {
      "your-id": {
        "name": "Display Name",
        "questions": [
          {
            "question": "Your question?",
            "options": ["A", "B", "C", "D"],
            "answer": 0, // index into options
            "explanation": "Why the answer is correct (optional)"
          }
        ]
      }
    }
  }
- Ensure `answer` is the zero-based index of the correct option.

Technical notes:
- Uses ES Modules ("type": "module" in package.json). Run with Node >= 18.
- No external dependencies; color output uses ANSI escape codes defined in src/colors.js.
- Input utilities in src/input.js provide consistent prompts and validation.
- Quiz logic in src/quiz.js includes shuffling with Fisher–Yates, a progress bar, and detailed results (including missed questions for review).

Troubleshooting:
- If you see raw escape sequences like \x1b[32m, switch to a modern terminal that supports ANSI colors.
- If Node complains about modules, verify Node is >= 18 and that you are running from the test-app directory so package.json is respected.

## License

This project is released under the MIT License.
