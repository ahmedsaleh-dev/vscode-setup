# 💻 My VS Code Setup

This repository contains my personal **Visual Studio Code setup** — including extensions, themes, and settings I use daily for web development.

## 🔧 Extensions I Use

- **Auto Close Tag** – Automatically close HTML/XML tags
- **Auto Import** – Auto-imports for JavaScript/TypeScript
- **Auto Rename Tag** – Auto renames paired HTML tags
- **Bracket Pair Color DLW** – Custom bracket coloring
- **DotENV** – `.env` file syntax support
- **ES7+ React/Redux/React-Native snippets** – Fast React snippets
- **Highlight Matching Tag** – Highlight open/close tags
- **indent-rainbow** – Makes indentation easier to read
- **Live Server** – Local dev server with auto reload
- **Material Icon Theme** – Icons for file explorer
- **MDX** – Language support for MDX
- **Path Intellisense** – Auto-completes file paths
- **Prettier** – Code formatter
- **Pretty TypeScript Errors** – Human-friendly TS errors
- **Tailwind CSS IntelliSense** – Tailwind autocomplete + hover docs
- **Thunder Client** – Lightweight REST API client

![extensions](extensions.png)

## ⚙️ My VS Code Settings (`settings.json`)

```json
{
  "editor.fontSize": 26,
  "editor.fontLigatures": true,
  "files.autoSave": "off",
  "editor.tabSize": 1,
  "editor.wordWrap": "on",
  "terminal.integrated.fontSize": 26,
  "emmet.includeLanguages": {
    "javascript": "javascriptreact"
  },
  "editor.minimap.enabled": false,
  "prettier.jsxSingleQuote": true,
  "prettier.semi": false,
  "prettier.singleQuote": true,
  "javascript.updateImportsOnFileMove.enabled": "always",
  "editor.formatOnPaste": true,
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "editor.cursorBlinking": "expand",
  "window.zoomLevel": 0,
  "workbench.secondarySideBar.defaultVisibility": "hidden",
  "workbench.editor.empty.hint": "hidden",
  "workbench.iconTheme": "material-icon-theme",
  "[snippets]": {
    "editor.defaultFormatter": "vscode.json-language-features"
  },
  "terminal.integrated.fontFamily": "monospace",
  "editor.fontWeight": "normal",
  "editor.fontFamily": "JetBrains Mono",
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "reactSnippets.settings.importReactOnTop": false
}
```
