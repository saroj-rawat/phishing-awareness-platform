# Phishing Awareness Platform

An interactive, web-based cybersecurity awareness platform designed to help users understand phishing attacks, recognise suspicious online activities, and develop safer digital habits.

The project provides simulated phishing examples, educational threat analysis, URL inspection, an interactive security quiz, and practical online safety guidance.

## Project Overview

Phishing is a type of cyberattack in which attackers attempt to deceive people into revealing sensitive information, clicking suspicious links, or performing actions that may compromise their security.

This platform provides an educational environment where users can explore different phishing scenarios, understand common warning signs, and learn how to respond more safely.

## Features

### 1. Homepage
- Introduction to phishing and online safety.
- Navigation to the platform's main sections.
- Overview of the available learning features.

### 2. Email Threat Analysis
- Collection of 15 simulated email examples.
- Examples of legitimate and suspicious emails.
- Explanations of common phishing indicators.
- Demonstrations of different social engineering techniques.

### 3. URL Risk Analyzer
- Accepts URLs for basic inspection.
- Uses JavaScript's `URL()` interface to examine URL components.
- Displays information such as protocol, hostname, subdomains, path, and query parameters.
- Checks for suspicious indicators such as IP-based URLs, excessive subdomains, URL shorteners, punycode, suspicious characters, and look-alike domains.
- Presents findings as educational guidance rather than a guaranteed security verdict.

### 4. Security Awareness Quiz
- Interactive multiple-choice questions.
- Immediate feedback on submitted answers.
- Explanations for both correct and incorrect responses.
- Reinforces understanding of phishing and online safety.

### 5. Safety Tips
- Practical recommendations for safer online behaviour.
- Guidance on recognising suspicious messages and links.
- Tips for protecting personal information and online accounts.

### 6. Training Completion Report
- Displays quiz performance.
- Provides feedback and explanations for answers.
- Summarises the user's training outcome.

## Screenshots

The following screenshots demonstrate the platform's main pages and functionality.

### Homepage

![Homepage - Main page](screenshots/homepage%201.png)

![Homepage - Project scope](screenshots/homepage%202%20.png)

![Homepage - Getting started](screenshots/homepage%203.png)

### Email Examples

![Email example 1](screenshots/example.png)

![Email example 2](screenshots/example%20%282%29.png)

![Email example 3](screenshots/example%20%283%29.png)

![Email example 4](screenshots/example%20%284%29.png)

![Email example 5](screenshots/example%20%285%29.png)

![Email example 6](screenshots/example%20%286%29.png)

![Email example 7](screenshots/example%20%287%29.png)

![Email example 8](screenshots/example%20%288%29.png)

![Email example 9](screenshots/example%20%289%29.png)

![Email example 10](screenshots/example%20%2810%29.png)

![Email example 11](screenshots/example%20%2811%29.png)

![Email example 12](screenshots/example%20%2812%29.png)

![Email example 13](screenshots/example%20%2813%29.png)

![Email example 14](screenshots/example%20%2814%29.png)

![Email example 15](screenshots/example%20%2815%29.png)

### Email Threat Analysis

![Threat analysis 1](screenshots/analysis.png)

![Threat analysis 2](screenshots/analysis%20%282%29.png)

![Threat analysis 3](screenshots/analysis%20%283%29.png)

![Threat analysis 4](screenshots/analysis%20%284%29.png)

![Threat analysis 5](screenshots/analysis%20%285%29.png)

![Threat analysis 6](screenshots/analysis%20%286%29.png)

![Threat analysis 7](screenshots/analysis%20%287%29.png)

![Threat analysis 8](screenshots/analysis%20%288%29.png)

![Threat analysis 9](screenshots/analysis%20%289%29.png)

![Threat analysis 10](screenshots/analysis%20%2810%29.png)

![Threat analysis 11](screenshots/analysis%20%2811%29.png)

![Threat analysis 12](screenshots/analysis%20%2812%29.png)

![Threat analysis 13](screenshots/analysis%20%2813%29.png)

### URL Risk Analyzer

![URL analyzer interface](screenshots/URL%20analyzer.png)

![URL analyzer result](screenshots/URL-result.png)

### Safety Tips

![Safety tips 1](screenshots/tips.png)

![Safety tips 2](screenshots/tips%20%282%29.png)

![Safety tips 3](screenshots/tips%20%283%29.png)

### Security Awareness Quiz

![Security quiz 1](screenshots/quiz.png)

![Security quiz 2](screenshots/quiz%20%282%29.png)

![Security quiz 3](screenshots/quiz%20%283%29.png)

![Security quiz 4](screenshots/quiz%20%284%29.png)

![Security quiz 5](screenshots/quiz%20%285%29.png)

### Training Completion Report

![Training report 1](screenshots/report.png)

![Training report 2](screenshots/report%20%283%29.png)

![Training report 3](screenshots/report%20%284%29.png)

![Training report 4](screenshots/report%20%285%29.png)

## Technologies Used

- **HTML5** – Structure and content of the web pages.
- **CSS3** – Styling, layout, and responsive design.
- **JavaScript** – Interactive functionality, URL inspection, quiz logic, and dynamic feedback.

## Project Structure

```text
phishing-awareness-platform/
│
├── index.html
├── email-viewer.html
├── report.html
├── quiz.html
├── tips.html
├── style.css
├── screenshots/
└── README.md
```

## Getting Started

### Run Locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a web browser.
4. Navigate through the platform to explore its features.

No additional package installation is required to run the basic frontend project.

## Project Limitations

- The URL analyzer uses basic heuristic checks and pattern matching. It cannot guarantee whether a URL or website is safe or malicious.
- The platform does not currently perform real-time website scanning or connect to external threat intelligence databases.
- Quiz results and training reports are designed for frontend-based educational use.
- The project does not currently include user authentication, a backend database, or persistent user progress tracking.
- Phishing examples are simulated for awareness and educational purposes.

## Future Scope

The platform can be enhanced through:

- Backend integration using Flask, Django, or Node.js.
- Database integration for storing user accounts, quiz results, and learning progress.
- User authentication and individual progress tracking.
- Training history and downloadable completion certificates.
- An administrative dashboard for managing learning content.
- Integration with trusted threat intelligence services for more advanced URL analysis.
- Automated testing and expanded input validation.

## Disclaimer

This platform is developed strictly for educational and cybersecurity awareness purposes. The email examples and suspicious URLs are simulated demonstrations.

The URL analyzer provides basic indicators and should not be treated as a substitute for professional security tools or manual verification.

**No basic suspicious indicators detected does not guarantee that a URL is safe. Manual verification is still required.**

## Author

**Saroj Rawat**  

---

*Developed as an academic project to promote phishing awareness and safer digital practices.*