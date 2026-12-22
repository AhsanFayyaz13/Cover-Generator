<h1 align="center">✉️ AI Cover Letter Generator</h1>

<p align="center"><b>Generate a tailored cover letter from your skills and a job description</b></p>

<p align="center">
  <a href="https://ahsanfayyaz13.github.io/Cover-Generator/"><img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2ea44f?style=for-the-badge" alt="Live demo" /></a>
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

## Overview

A single-file web app that uses Google's Gemini API to draft a professional cover letter from your skills/resume summary and the job you are applying for. Built to practise front-end development and API integration.

**Live demo:** https://ahsanfayyaz13.github.io/Cover-Generator/

![Screenshot](Screenshot.png)

## Features

- 🤖 AI-generated cover letters using the `gemini-2.5-flash` model
- 🧩 Simple two-panel layout: your skills/resume and the job description
- 📱 Responsive Tailwind CSS interface
- 📋 One-click copy of the generated letter
- 🔁 Automatic retry with exponential backoff for transient API errors

## Tech stack

HTML · Tailwind CSS (CDN) · JavaScript · Google Gemini API — all in one `index.html` file.

## Run locally

```bash
git clone https://github.com/AhsanFayyaz13/Cover-Generator.git
cd Cover-Generator
# open index.html in your browser, or serve it:
npx serve .
```

You will need your own Google Gemini API key for generation to work; never commit a real key to a public repo.

## Project structure

```text
Cover-Generator/
├── index.html      # Entire app: markup, styles and script
└── Screenshot.png  # App screenshot
```

## Author

**Ahsan Fayyaz** — BSCS student at IIUI, Islamabad.
[Portfolio](https://ahsan-fayyaz-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ahsan-fayyaz-a0a3a429a) · [GitHub](https://github.com/AhsanFayyaz13)
