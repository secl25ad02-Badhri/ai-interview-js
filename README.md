# AI Interview Answer Evaluator

Evaluate interview answers with the Gemini API. Built with HTML, CSS and JavaScript.

## Features
- Pick one of 9 built-in questions or type your own
- Get a score out of 10, strengths, areas for improvement and a sample answer

## Setup
1. Get a free API key from https://aistudio.google.com
2. Create a file named `config.js` next to `index.html`:
   ```js
   const GEMINI_API_KEY = "your-key-here";
   ```
3. Open `index.html` with VS Code Live Server.

`config.js` is git-ignored. Never commit your key.