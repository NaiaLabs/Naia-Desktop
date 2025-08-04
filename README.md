# AGENT-NAIA Desktop

AGENT-NAIA Desktop is a GUI Agent application that allows you to control your computer using natural language and visual recognition.

## Features

- 🤖 Natural language control powered by Vision-Language Model
- 🖥️ Screenshot and visual recognition support
- 🎯 Precise mouse and keyboard control
- 💻 Cross-platform support (Windows/MacOS/Browser)
- 🔄 Real-time feedback and status display
- 🔐 Private and secure - fully local processing

## Quick Start

### Prerequisites

- Node.js (version 18 or higher) - Download from [nodejs.org](https://nodejs.org)
- npm (comes with Node.js) or pnpm package manager
- Electron (for desktop app functionality)

### Installation

**⚠️ Important: Run Command Prompt as Administrator on Windows**

1. Clone this repository:
```bash
git clone <your-repository-url>
cd agent-naia-desktop
```

2. Install required tools:
```bash
# Install pnpm globally
npm install -g pnpm

# Install electron as dev dependency
npm install electron --save-dev
```

3. Install project dependencies:
```bash
npm install
pnpm install
```

4. Build workspace packages:
```bash
pnpm run build
```

5. Start the application:
```bash
npm run dev:agent-naia
```

## Usage

1. Launch the application
2. Use natural language to describe what you want to do
3. The agent will interpret your request and control your computer accordingly
4. Monitor the real-time feedback and status display

## Examples

- "Please help me open VS Code and create a new file"
- "Take a screenshot of the current screen"
- "Navigate to the settings and change the theme"

## Development

### Building
```bash
npm run build
```

### Running in Development Mode
```bash
npm run dev:agent-naia
```

## License

This project is licensed under the Apache License 2.0.

## Support

For questions and support, please create an issue in this repository.
