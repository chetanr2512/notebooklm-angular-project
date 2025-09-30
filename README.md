# NotebookLM AI Clone

A complete Angular application that replicates Google NotebookLM functionality with AI-powered PDF analysis.

## Features

- Upload and view PDF documents
- AI-powered question answering using Perplexity AI
- Interactive chat interface
- Citation system with page references
- Responsive design

## Prerequisites

- Node.js 18+
- Angular CLI
- Perplexity AI API key

## Installation

1. Install dependencies:
```bash
npm install
```

2. Set up backend server (see server/ directory)

3. Start the development server:
```bash
ng serve
```

4. Navigate to `http://localhost:4200`

## Configuration

Create `src/environments/environment.ts`:
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api'
};
```

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## License

MIT License