# VueJS

# Markdown Editor – VueJS

This project is a Vue 3 (Vue.js) + TypeScript conversion of my second-semester Markdown Editor exam, originally implemented in React.

The goal of this project was to reproduce the same functionality and user experience using Vue 3.


## Features

- Live Markdown editor
- Syntax-highlighted preview
- Rendered HTML output
- Upload Markdown files (`.md`, `.txt`)
- Download Markdown files
- Save to API (demo)
- Load from API by ID (demo)



## Save / Load Behavior (Important)

This application uses **JSONPlaceholder**, a demo API.

- Saving returns a generated ID (e.g. `101`)
- Loading works with IDs **1–100**
- JSONPlaceholder does not permanently store new data

This behavior matches the original React implementation.


## Tech Stack

- Vue 3
- TypeScript
- Vite
- CodeMirror
- Marked
- DOMPurify


## Project Setup

```bash
npm install
npm run dev

## Deployment
This project is deployed using 
Live Demo: (https://markdownassessment.netlify.app)