# Meme Dictionary

A React-based meme search website.

## Project Structure Explained

### Root Files

**`package.json`**
- This is like a recipe card for your project
- Lists all the tools and libraries your website needs (like React)
- Contains commands to start, build, and test your website
- When you run `npm install`, it reads this file and downloads everything listed

**`.gitignore`**
- Tells Git (version control) which files to ignore
- Prevents uploading unnecessary files like `node_modules` (where all your dependencies are stored)
- Keeps your repository clean

**`README.md`**
- A documentation file (this file!)
- Explains what your project is and how to use it
- Written in Markdown format

### `public/` Folder

**`public/index.html`**
- The main HTML file that loads when someone visits your website
- Contains the basic structure of your webpage
- Has a `<div id="root">` where React will inject all your components
- This is the only HTML file you'll need - React handles the rest!

### `src/` Folder (Source Code)

**`src/index.js`**
- The entry point of your React application
- This is the first JavaScript file that runs
- It finds the `<div id="root">` in your HTML and tells React to start rendering your app there
- Imports and renders the `App` component

**`src/index.css`**
- Global styles that apply to your entire website
- Resets default browser styles and sets up basic typography
- Styles that should be consistent across all pages

**`src/App.js`**
- The main React component - think of it as the "homepage" of your app
- This is where you'll build the main structure of your meme search website
- Currently shows a simple header, but you'll expand this with search functionality

**`src/App.css`**
- Styles specific to the `App` component
- Controls how your main app looks (colors, layout, spacing)

## Getting Started

1. Install dependencies:
   ```
   npm install
   ```

2. Start the development server:
   ```
   npm start
   ```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Next Steps

- Add a search bar component
- Create meme card components to display results
- Connect to a meme API
- Add routing for different pages

