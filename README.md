# CareerNexus AI — Agentic Career Ecosystem

CareerNexus AI is an AI-powered career support platform concept designed to help students, freshers, and job seekers explore career paths, prepare application materials, discover opportunities, improve skills, and practise interviews.

## Project status

The uploaded project currently contains a browser-based HTML prototype. It uses sample/demo records and client-side state. Features that require real authentication, persistent storage, verified job feeds, recruiter integrations, or a production AI backend must be connected and tested before deployment.

> **Important:** Opportunity listings, candidate profiles, application statuses, internship progress, certificates, and analytics shown in the demo are sample data. They are not proof of a real vacancy, selection, placement, internship, or certificate.

## Key features in the prototype

- Career discovery based on education, skills, interests, goals, salary expectations, and location.
- Resume builder with multiple layouts, editable summaries/highlights, version handling, and print/export support.
- Personal AI career assistant concept with eight specialist agents:
  - Career Guidance Agent
  - Resume Building Agent
  - Job Search Agent
  - Internship Search Agent
  - Resume Matching Agent
  - Interview Preparation Agent
  - Skill Development Agent
  - Application Tracking Agent
- Opportunity browsing and skill-match scoring using the demo opportunity catalog.
- Human approval step before opening or proceeding to external application portals.
- Mock interview question practice, with browser speech features where supported.
- Skill-development roadmap and six-month program tracking concept.
- Admin dashboard concept for user, company, and program management.
- Light/dark theme and dashboard charts.

## Technology used in the supplied HTML prototype

- HTML5
- CSS3
- JavaScript (vanilla)
- Tailwind CSS via CDN
- Chart.js
- Browser SpeechSynthesis and SpeechRecognition APIs (browser-dependent)
- Google Fonts (Inter)

The source also contains an optional Gemini API request path with a local fallback. The API key is blank in the supplied file, so live Gemini responses are not configured by default.

## Getting started

### Option 1: Open the HTML prototype

1. Clone or download this repository.
2. Locate the main HTML file (for example, `careernexus_ai_agentic_career_ecosystem.html`).
3. Open it in a modern browser such as Chrome, Edge, or Firefox.
4. Keep an internet connection available for CDN-hosted Tailwind CSS, Chart.js, and Google Fonts.

You can also use the VS Code **Live Server** extension:

1. Open the project folder in VS Code.
2. Install the Live Server extension if it is not already installed.
3. Right-click the HTML file.
4. Select **Open with Live Server**.

No build command is required for the standalone HTML prototype.

## Configuration and security

- Never commit API keys, passwords, OAuth client secrets, database credentials, or private environment files.
- Do not put a production AI API key in browser-side JavaScript. Browser code is visible to users. Route AI requests through a secured backend.
- The admin username and demo data in a client-side prototype are not secure authentication. Implement server-side authentication, authorization, password hashing, and audit logging before real use.
- Add a backend database and server-side validation before storing real user profiles, resumes, or application records.
- Obtain user consent and apply appropriate privacy and data-retention controls before sharing resumes or personal information with recruiters or third parties.

## Suggested repository layout

```text
AI_Career_Web_App/
├── README.md
├── LICENSE
├── .gitignore
├── careernexus_ai_agentic_career_ecosystem.html
├── frontend/                 # If a separate frontend is added
└── backend/                  # If a backend service is added
```

The folders are suggested; keep the structure that matches your actual repository.

## Contributing

1. Create a branch for your change.
2. Make focused changes and test them in a browser.
3. Do not commit secrets, personal user data, generated credentials, or local environment files.
4. Open a pull request describing the change and the tests performed.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
