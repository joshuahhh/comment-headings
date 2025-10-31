# Comment Headings

A VS Code extension that makes comments starting with `// #` appear larger and bold, perfect for creating visual section headings in your code.

## Features

- Automatically detects comments that start with `// #`
- Displays them with larger font size (1.3x) and bold weight
- Works in real-time as you type
- Works with any programming language that uses `//` style comments

## Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Compile the extension:
   ```bash
   npm run compile
   ```

3. Open this folder in VS Code

4. Press `F5` to launch a new VS Code window with the extension loaded

5. To install permanently, press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux), type "Developer: Install Extension from Location" and select this folder

## Usage

Simply add comments in your code starting with `// #`:

```javascript
// # This is a heading
function myFunction() {
    // Regular comment
    console.log('hello');
}

// # Another section
const data = [];
```

The `// # ...` comments will automatically appear larger and bold!
