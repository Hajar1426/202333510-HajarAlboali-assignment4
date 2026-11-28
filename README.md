# Hajar Alboali — Personal Portfolio

### SWE 363 | Assignment 4 — Personal Web Application

**Learn. Build. Improve.**

## Project Overview

This project is my final personal portfolio web application developed for SWE 363. It brings together the knowledge and functionality developed throughout Assignments 1, 2, 3, and 4.

The portfolio showcases my academic background, technical skills, university projects, and GitHub repositories through a professional, responsive, and interactive interface.

The application is built using HTML, CSS, and JavaScript without additional frameworks.

## Live Website

**[Visit My Portfolio](https://hajar1426.github.io/202333510-HajarAlboali-assignment4/)**

The application is publicly deployed using GitHub Pages. No installation is required to access the live website.

## Features

### Professional Hero Section

- Personal introduction and academic background.
- Custom HA initials graphic.
- Quick navigation buttons.
- Responsive layout for desktop and mobile devices.

### Technical Skills

A dedicated section showcasing six technologies:

- Java
- SQL
- HTML5
- CSS3
- JavaScript
- Git and GitHub

Each skill card includes a lightweight SVG icon and a description.

### Interactive Project Showcase

The portfolio presents two academic projects:

- **Database Management System:** A relational database developed using SQL and integrated with Java.
- **Interactive Star Game:** An interactive color-matching game developed in Java.

Project features include:

- Technology tags.
- Live keyword searching.
- Alphabetical sorting.
- Combined filtering and sorting.
- Expandable project details.
- Helpful feedback when no projects match a search.

### Dynamic GitHub Integration

The application integrates two GitHub REST API endpoints to retrieve:

- Public repository names and descriptions.
- Repository links.
- Public repository count.
- Follower count.
- Following count.

Loading messages and error handling provide feedback when external requests are unsuccessful.

### Persistent Light/Dark Mode

Visitors can switch between light and dark themes.

The selected preference is saved using localStorage and restored when the website is refreshed or reopened in the same browser.

### Contact Form

The contact form includes required-field validation, email-format validation, and inline confirmation.

**Note:** The form is a front-end demonstration and does not send or store actual messages.

### Additional Features

- Floating Back-to-top button.
- Smooth scrolling.
- Project card hover effects.
- Reduced-motion support.
- Custom HA favicon.
- Responsive navigation and layouts.
- Optimized image dimensions and lazy loading.

## Project Evolution

| Assignment | Main Contributions |
|---|---|
| Assignment 1 | Basic portfolio structure, styling, and responsive design |
| Assignment 2 | Project searching, improved contact form feedback, and animations |
| Assignment 3 | GitHub API integration, combined filtering and sorting, persistent theme management, and performance optimization |
| Assignment 4 | Professional redesign, technical skills, expandable project details, dynamic GitHub statistics, improved navigation, and public deployment |

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic website structure |
| CSS3 | Styling, responsive layouts, and animations |
| JavaScript | Application logic and interactivity |
| GitHub REST API | Dynamic external data |
| localStorage | Persistent theme management |
| SVG | Skill icons and favicon |
| Git and GitHub | Version control |
| GitHub Pages | Public deployment |
| IntelliJ IDEA | Development environment |
| Chrome Lighthouse | Performance and quality testing |

## Project Structure

```text
202333510-HajarAlboali-assignment4/
├── assets/
│   └── images/
│       ├── backend-java.png
│       ├── images.png
│       └── favicon.svg
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
├── .gitignore
├── index.html
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser such as Safari or Google Chrome.
- Git for cloning the repository.
- A code editor such as IntelliJ IDEA or Visual Studio Code.
- Internet connectivity for GitHub API functionality.

No additional dependencies or package installation are required.

### Local Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Hajar1426/202333510-HajarAlboali-assignment4.git
   ```

2. Navigate to the project directory:

   ```bash
   cd 202333510-HajarAlboali-assignment4
   ```

3. Open the folder in your preferred code editor.

4. Open index.html using a local development server, such as IntelliJ IDEA's built-in web server.

Alternatively, if Python 3 is installed, start a local server:

```bash
python3 -m http.server 8000
```

Then visit:

`http://localhost:8000`

## Quick User Guide

| Action | Instructions |
|---|---|
| Navigate the website | Select a section from the navigation bar |
| View technical skills | Select Skills |
| Search projects | Enter a keyword such as SQL, Java, or Star |
| Sort projects | Select an option from the sorting dropdown |
| View project details | Select View Project Details |
| Collapse project details | Select Hide Project Details |
| Explore GitHub repositories | Navigate to GitHub and select a repository link |
| Change appearance | Select Dark Mode or Light Mode |
| Test the contact form | Enter valid information and select Send Message |
| Return to the top | Select the floating arrow button |

A more detailed user guide is available in the technical documentation.

## Performance and Testing

The publicly deployed website was evaluated using Google Chrome Lighthouse.

### Final Mobile Lighthouse Results

| Category | Score |
|---|---:|
| Performance | 100/100 |
| Accessibility | 100/100 |
| Best Practices | 100/100 |
| SEO | 100/100 |

Additional test runs achieved performance scores of 97 and 99, with perfect scores in the other categories.

### Optimization Techniques

- Lazy loading for project images.
- Reduced Java image dimensions.
- Lightweight inline SVG icons.
- Reusable JavaScript logic.
- No unnecessary external frameworks.
- Passive scroll event handling.
- SEO meta description.

### Functional Testing

The application was tested in Safari and Google Chrome across different screen widths.

Navigation, project filtering and sorting, expandable details, GitHub integration, theme persistence, contact form validation, and the Back-to-top button were verified.

Lighthouse scores may vary depending on network conditions and the testing environment.

## Deployment

The application is hosted using GitHub Pages.

- Publishing branch: main
- Publishing directory: / (root)
- Protocol: HTTPS

Updates pushed to the publishing branch are automatically redeployed.

## Documentation

- [Technical Documentation and User Guide](docs/technical-documentation.md)
- [AI Usage Report](docs/ai-usage-report.md)

## Presentation

The final presentation demonstrates the application, technical architecture, innovative features, development challenges, AI integration, and future improvements.

Presentation materials are organized in the presentation directory.

## AI Integration

ChatGPT (GPT-6.2) was used to assist with:

- Professional design suggestions.
- HTML, CSS, and JavaScript implementation.
- Debugging and problem-solving.
- API integration.
- Performance optimization.
- Technical explanations.
- Documentation and presentation preparation.

AI-generated suggestions were reviewed, adapted, and tested before being incorporated into the application.

Complete AI usage details and the mandatory declaration are provided in the AI Usage Report. Conversation logs and original AI-generated artifacts are prepared separately for academic submission.

## Known Limitations

- The contact form does not deliver actual messages.
- GitHub API functionality depends on internet connectivity and API rate limits.
- Theme preferences are stored locally within the browser.
- GitHub Pages supports static hosting without backend processing.

## Future Improvements

- Functional contact form with backend integration.
- Additional academic and personal projects.
- Downloadable résumé.
- Project screenshots and live demonstrations.
- Improved API caching and retry mechanisms.

## Author

**Hajar Alboali**

Student ID: 202333510

Software Engineering Student

King Fahd University of Petroleum and Minerals (KFUPM)

SWE 363 — Assignment 4

---

Learn. Build. Improve.