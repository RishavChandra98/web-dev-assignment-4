# Prompt Quizzer

A five-question web development quiz for Web Dev I Lab Assignment 4. It runs in the browser console using JavaScript.

## Run the quiz

1. Open `quiz.js` in VS Code or Notepad.
2. Open `about:blank` in Chrome or Edge. Press `Ctrl + Shift + J` on Windows or `Cmd + Option + J` on Mac to open the browser console.
3. Copy the full contents of `quiz.js`, paste them into the console, and press Enter.
4. Type an answer in each prompt. Click **OK** on the feedback alert to continue. The last alert shows your score out of five.
5. To play again in the same console session, type `runQuiz()` and press Enter.

## How it works

- `quizQuestions` stores the questions and answers as objects in an array.
- `runQuiz()` starts the score at zero and uses a `for` loop to ask each question with `prompt()`.
- `toLowerCase()` ignores capitalization and `trim()` removes leading and trailing spaces. Cancelled and empty answers count as incorrect.
- An `if` statement adds one point for a correct answer. `alert()` shows feedback after each question and the total after the loop.

## Quick test

Enter `html`, `  CSS  `, `Python`, `alert`, and `prompt` in order. The third answer should show the correct answer, `JavaScript`, and the final score should be **4 out of 5**.
