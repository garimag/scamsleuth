# ScamSleuth

ScamSleuth is a browser-based React application that extracts text from an uploaded screenshot with Tesseract.js and checks it for common scam warning signs.

## Quickest way to open the included website

The project already contains a production build in the `dist` folder. It must be opened through a local web server; do not double-click `dist/index.html`.

### macOS

1. Unzip the project.
2. Open the unzipped `ScamSleuth-fixed` folder.
3. Double-click `start-mac.command`.
4. Keep the Terminal window open.
5. Open this address in your browser:

```text
http://localhost:8000
```

If macOS blocks the script, Control-click `start-mac.command`, choose **Open**, and confirm. If it reports a permission error, run this once from Terminal:

```bash
chmod +x start-mac.command
./start-mac.command
```

### Windows

1. Unzip the project.
2. Open the unzipped `ScamSleuth-fixed` folder.
3. Double-click `start-windows.bat`.
4. Keep the Command Prompt window open.
5. Open this address in your browser:

```text
http://localhost:8000
```

The launch scripts require Python 3. If Python is not installed, use the development method below instead.

## Run the source code for development

Use this method when you want to edit the React files and see your changes immediately.

### Requirements

- Node.js 20.19 or newer, or Node.js 22.12 or newer
- npm, which is included with Node.js

### Commands

Open Terminal or Command Prompt inside the project folder and run:

```bash
npm install
npm run dev
```

Vite will display a local address, usually:

```text
http://localhost:5173
```

Open that address in your browser.

Stop the development server by pressing `Ctrl+C` in Terminal or Command Prompt.

## Create a new production build

After changing the source code, run:

```bash
npm run build
```

This replaces the browser-ready files inside `dist`.

To test the new build, run:

```bash
npm run preview
```

Then open the address shown by Vite, usually:

```text
http://localhost:4173
```

## Important: do not open the source HTML directly

Do not run the project by double-clicking the root `index.html`.

That file loads:

```text
/src/main.jsx
```

The source contains JSX and npm dependencies that must be processed by Vite. Opening it as a normal `file://` page can produce a blank screen, module errors, or blocked asset requests.

## How to use ScamSleuth

1. Open the website through one of the local-server methods above.
2. Upload a clear screenshot containing a suspicious message.
3. Start the scan.
4. Wait while OCR extracts the text.
5. Review the detected warning signs and safety guidance.

For better OCR results:

- Use a sharp, uncropped screenshot.
- Make sure the text is large and readable.
- Avoid glare, blur, and decorative backgrounds.
- Crop out unrelated parts of the screen when possible.

## Internet requirement

The interface can load from the included local build. During OCR, Tesseract.js may need internet access to load browser worker, OCR engine, or English-language data files unless those resources are later bundled locally.

If the website opens but image analysis does not start, check:

- Internet connection
- Browser content blockers
- Firewall or school/work network restrictions
- Browser console errors

## Project structure

```text
ScamSleuth-fixed/
├── dist/                 Production website
├── public/               Static assets
├── src/
│   ├── App.jsx           Main React interface and scam analysis
│   ├── App.css           Component styling
│   ├── index.css         Global styling
│   └── main.jsx          React entry point
├── index.html            Vite source entry
├── package.json          Dependencies and commands
├── start-mac.command     Starts the included build on macOS
├── start-windows.bat     Starts the included build on Windows
└── vite.config.js        Vite configuration
```

## Available npm commands

```bash
npm run dev       # Start the development server
npm run build     # Generate the production build
npm run preview   # Preview the production build
npm run lint      # Check the source code
```
