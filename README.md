# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts. Choose a topic, answer multiple-choice questions, and review explanations and your results directly in the terminal.

## Features

- Choose from JavaScript Basics, Node.js Fundamentals, and General Programming categories.
- Take all available questions or select a shorter quiz when the category has enough questions.
- Answer shuffled multiple-choice questions with a visual progress bar.
- See whether each answer is correct, along with an explanation when available.
- Review incorrect answers and view a final score with a performance message.
- Replay quizzes without restarting the program.
- Use colored terminal output, implemented with built-in ANSI escape codes.

## File Structure

```text
quiz-cli/
├── data/
│   └── questions.json  # Quiz categories, questions, answer indexes, and explanations
├── src/
│   ├── colors.js       # ANSI terminal color helpers
│   ├── input.js        # Readline prompts and selection helpers
│   └── quiz.js         # Quiz logic, progress, scoring, and results
├── index.js            # Application entry point and main quiz flow
└── package.json        # Project metadata, Node.js requirement, and npm scripts
```

## Setup Instructions

### Prerequisites

- [Node.js](https://nodejs.org/) version 18 or later.
- npm, which is normally included with Node.js.
- A terminal that supports interactive input. ANSI colors are used for styling output.

### Installation

Clone the repository and move into its directory:

```bash
git clone https://github.com/ausard/quiz-cli.git
cd quiz-cli
```

This project uses only Node.js built-in modules and has no third-party dependencies, so there is no package installation step required.

### Running the app

Start the quiz from the project directory:

```bash
npm start
```

You can also run the entry point directly:

```bash
node index.js
```

To run the configured Node.js test command:

```bash
npm test
```

`npm test` invokes Node's built-in test runner (`node --test`). The repository does not currently include test files, so this command may report that no tests were found.

## Usage Examples

Start the game:

```bash
npm start
```

Follow the numbered menus in the terminal. For example, enter a category number, choose the number of questions, then enter the number matching your answer. Press Enter when prompted to continue. At the end, review your score and missed questions, then answer `y` or `n` when asked whether to play again.

The question data is stored in `data/questions.json`. A category has a display name and a `questions` array; each question contains the prompt, answer options, the zero-based index of the correct option, and an optional explanation. For example:

```json
{
  "question": "What keyword is used to declare a constant in JavaScript?",
  "options": ["var", "let", "const", "define"],
  "answer": 2,
  "explanation": "The 'const' keyword declares a block-scoped constant that cannot be reassigned."
}
```

To add quiz content, add questions in this format to an existing category in `data/questions.json`. The `answer` value is a zero-based array index, so `2` refers to the third option.

## Technologies Used

- **JavaScript (ES modules):** Application code uses `import`/`export` syntax.
- **Node.js 18+:** Runs the CLI and provides the built-in file system, path, URL, readline, and test-runner modules.
- **JSON:** Stores quiz categories and question content.
- **ANSI escape codes:** Provide terminal colors without external packages.

There are no third-party runtime dependencies listed in `package.json`.

