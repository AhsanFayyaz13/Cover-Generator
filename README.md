# AI Cover Letter Generator

A sleek, modern web application that leverages the power of Google's Gemini generative AI to create tailored, professional cover letters in seconds. This project is designed to showcase skills in front-end development, API integration, and creating polished, user-centric tools.

-----
![Screenshot](Screenshot.png)
## ✨ Features

  * **AI-Powered Content:** Utilizes the `gemini-2.5-flash` model to generate high-quality, relevant cover letters based on user input.
  * **Dynamic & Responsive UI:** Built with **Tailwind CSS** for a fully responsive design that looks great on desktops, tablets, and mobile devices.
  * **Simple Interface:** An intuitive two-panel layout for entering a resume/skills and a job description.
  * **Robust Error Handling:** Includes an automatic retry mechanism with exponential backoff for API calls to handle transient network issues gracefully.
  * **Instant Copy:** A "Copy to Clipboard" feature allows users to easily grab the generated text.
  * **Polished UX:** Features loading spinners, placeholder content, and subtle animations for a smooth user experience.
  * **Self-Contained:** The entire application is contained within a single HTML file, making it incredibly portable and easy to deploy.

-----

## 🛠️ Tech Stack

  * **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
  * **AI Model:** Google Gemini API

-----

## 🚀 How It Works

1.  The user pastes their resume/skills and the target job description into the respective text areas.
2.  Upon clicking **"Generate,"** the application constructs a detailed prompt for the Gemini API.
3.  A `POST` request is sent to the Gemini API endpoint. The `fetchWithRetry` function handles the request, automatically retrying up to 3 times if it fails.
4.  The AI model processes the inputs and generates a tailored cover letter.
5.  The response is parsed, and the generated text is displayed in the output panel.

-----

## ⚙️ Setup & Installation

No complex setup is required\! Because this is a self-contained application, you can run it directly in your browser.

1.  Clone this repository or download the `ai-cover-letter-generator.html` file.
2.  Open the `ai-cover-letter-generator.html` file in any modern web browser (like Chrome, Firefox, or Edge).

That's it\! The application is ready to use.

-----

## 📄 Usage

1.  **Paste Your Resume:** Add your resume content or a summary of your key skills and professional experience into the left text area.
2.  **Paste the Job Description:** Copy the full job description from the listing and paste it into the right text area.
3.  **Generate:** Click the **"Generate Cover Letter"** button.
4.  **Review & Copy:** The generated cover letter will appear in the right-hand panel. Use the copy button to save it to your clipboard for editing and use.
