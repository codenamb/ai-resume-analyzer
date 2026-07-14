# AI Resume Analyzer (Resumo)

An intelligent resume analyzer built with AI to help job seekers create ATS-friendly resumes. The application reviews resume content, structure, skills, and writing style, assigns category-wise scores, and provides personalized recommendations for improvement through an intuitive and responsive dashboard.

## Features

- 📄 Upload and parse resumes (PDF)
- 🤖 AI-powered analysis of content, structure, and skills
- 📊 Category-wise scoring dashboard
- 💡 Personalized improvement recommendations
- 🔐 Auth, file storage, and KV storage powered by Puter.js

## Tech Stack

- **React Router v7**
- **Vite**
- **TypeScript**
- **Puter.js** (auth, file storage, KV storage, AI)

## Prerequisites

Before you begin, make sure you have the following installed on your device:

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [npm](https://www.npmjs.com/) (comes bundled with Node.js)
- [Git](https://git-scm.com/)

You can check if these are already installed by running:

```bash
node -v
npm -v
git -v
```

## Getting Started

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/codenamb/ai-resume-analyzer.git
```

### 2. Move into the project folder

```bash
cd ai-resume-analyzer
```
cd vite

### 3. Install dependencies

```bash
npm install
```

### 4. Run the development server

```bash
npm run dev
```

### 5. Open the app

Once the server starts, it will print a local URL in your terminal (usually something like):

```
http://localhost:5173
```

Open that link in your browser to use the app.

## Stopping the Server

To stop the development server, go back to your terminal and press:

```
Ctrl + C
```

## Troubleshooting

- **`npm install` fails** — Make sure you're using a supported Node.js version (v18+). Delete the `node_modules` folder and `package-lock.json`, then run `npm install` again.
- **Port already in use** — If `localhost:5173` is busy, Vite will automatically try the next available port (e.g., `5174`). Check your terminal output for the correct URL.
- **Blank page or errors in browser** — Open the browser console (F12) to check for errors, and make sure `npm run dev` is still running in your terminal.

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](https://github.com/codenamb/ai-resume-analyzer/issues) if you'd like to contribute.

## License

This project is open source and available for personal and educational use.
