# Technical Documentation — Assignment 4

## 1. Project Overview

**Project:** Personal Portfolio Web Application  
**Course:** SWE 363 — Web Engineering  
**Student:** Hajar Alboali  
**Student ID:** 202333510

This project represents the final stage of developing my personal portfolio web application. It builds upon Assignments 1, 2, and 3 by combining previous functionality with professional design improvements, innovative features, performance optimization, and public deployment.

The application showcases my academic background, technical skills, university projects, and GitHub repositories through a responsive and interactive interface.

**Live Website:**  
https://hajar1426.github.io/202333510-HajarAlboali-assignment4/

## 2. Project Objectives

- Deliver a complete and publicly accessible portfolio application.
- Demonstrate practical web development and software engineering skills.
- Provide a professional, responsive, and user-friendly interface.
- Integrate external services and dynamic functionality.
- Demonstrate effective state management and error handling.
- Apply performance optimization and accessibility practices.
- Use AI responsibly throughout the development process.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic structure and website content |
| CSS3 | Styling, layouts, animations, and responsive design |
| JavaScript | Interactive functionality and dynamic content |
| GitHub REST API | Retrieving repositories and profile statistics |
| Web Storage API | Persistent theme preferences |
| SVG | Lightweight skill icons and custom favicon |
| Git | Version control |
| GitHub | Source code hosting |
| GitHub Pages | Live website deployment |
| IntelliJ IDEA | Development environment |
| Google Chrome Lighthouse | Performance and website quality evaluation |

## 4. System Architecture

The application follows a lightweight, client-side architecture without requiring a backend server or additional frameworks.

```text
Visitor's Browser
        |
        v
    index.html
        |
        +---- css/styles.css
        |
        +---- js/script.js
        |          |
        |          +---- GitHub REST API
        |          |
        |          +---- localStorage
        |
        +---- assets/images/
```

### Presentation Layer

HTML defines the website structure, while CSS controls its appearance, responsive layouts, animations, and theme styling.

### Application Logic Layer

JavaScript handles user interactions, project filtering and sorting, expandable project details, API requests, theme management, contact form feedback, and scrolling behavior.

### External Data Layer

The GitHub REST API provides public repository information and profile statistics.

### Local Storage Layer

The browser's localStorage stores the visitor's selected theme across page reloads.

### Hosting Layer

GitHub Pages hosts the static application and makes it publicly accessible through HTTPS.

## 5. Project Structure

```text
202333510-HajarAlboali-assignment4/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── backend-java.png
│       ├── images.png
│       └── favicon.svg
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
├── README.md
└── .gitignore
```

The presentation directory contains the planned final presentation deliverables.

## 6. Application Features

### 6.1 Professional Hero Section

The redesigned Hero section introduces my academic background and interests through a modern two-column layout.

It includes:

- A personal introduction.
- An initials-based HA profile graphic.
- A blue and grey gradient background.
- Quick navigation buttons for Projects and Contact.
- Responsive positioning of the profile graphic.

On smaller screens, the profile graphic appears above the introduction to improve the mobile experience.

### 6.2 Technical Skills

The Technical Skills section presents six technologies:

- Java
- SQL
- HTML5
- CSS3
- JavaScript
- Git and GitHub

Each skill card includes an SVG icon, a title, and a short description.

The icons are embedded directly in HTML, avoiding additional icon libraries and external resource requests.

### 6.3 Project Showcase

The application showcases two academic projects:

**Database Management System**

A relational database developed for ICS 321 with a teammate using SQL and Java.

**Interactive Star Game**

An interactive Java game where players match a ball with the corresponding color of a multicolored star.

Each project card contains an image, title, description, technology tags, and expandable project information.

### 6.4 Combined Project Filtering and Sorting

Visitors can search for projects using keywords and select one of three sorting options:

- Default Order
- Name (A–Z)
- Name (Z–A)

The application combines filtering and sorting through JavaScript array methods and conditional logic.

The implementation:

1. Reads the search input.
2. Retrieves the selected sorting option.
3. Filters matching projects.
4. Sorts the matching results.
5. Updates the displayed project cards.
6. Shows a helpful message when no projects match.

### 6.5 Interactive Project Details

Each project includes a View Project Details button.

Visitors can expand or collapse additional information containing:

- Project overview.
- Skills applied.
- Learning outcomes.

JavaScript identifies the corresponding details section using the aria-controls attribute and updates its visibility.

The aria-expanded attribute and button text are updated to reflect the current state.

A reusable event-handling implementation supports multiple project cards without duplicating the interaction logic.

### 6.6 GitHub Repository Integration

The application retrieves public repositories using the GitHub REST API.

**Endpoint:**

`https://api.github.com/users/Hajar1426/repos?sort=updated&per_page=6`

The implementation uses fetch(), async/await, JSON processing, and DOM manipulation.

Repository cards display:

- Repository name.
- Repository description or fallback text.
- A link to the GitHub repository.

The application provides loading, empty-state, and error feedback.

### 6.7 Dynamic GitHub Statistics

Assignment 4 introduces an additional API integration that retrieves public GitHub profile information.

**Endpoint:**

`https://api.github.com/users/Hajar1426`

The application displays:

- Public repository count.
- Follower count.
- Following count.

The statistics are retrieved dynamically rather than hardcoded.

Repository information and profile statistics use independent API requests and error-handling logic, allowing either feature to continue working if the other request fails.

### 6.8 Persistent Light/Dark Mode

Visitors can switch between light and dark themes using the navigation button.

JavaScript adds or removes the dark-mode class from the body element.

The selected theme is saved using localStorage.setItem() and retrieved using localStorage.getItem() when the application loads.

The selected preference remains active across page reloads within the same browser and website origin.

All new Assignment 4 sections include dark-mode styling.

### 6.9 Back-to-top Navigation

A floating Back-to-top button improves navigation on the longer portfolio page.

The button becomes visible when the visitor scrolls more than 300 pixels.

Clicking it returns the visitor to the top of the page.

The implementation uses a passive scroll event listener and respects reduced-motion preferences.

### 6.10 Contact Form

The contact form includes Name, Email, and Message fields.

Required-field validation and email-format validation help prevent invalid submissions.

JavaScript provides inline confirmation after valid input.

**Limitation:** The contact form is a front-end demonstration. It does not send emails or store submitted messages because the application does not include a backend.

### 6.11 Custom Favicon

A lightweight SVG favicon displays the HA initials using the portfolio's blue color scheme.

It improves the website's visual identity and resolves the missing favicon resource error identified during Lighthouse testing.

## 7. Innovation and Professional Design

Assignment 4 introduces several improvements beyond the previous assignments:

| Improvement | Benefit |
|---|---|
| Redesigned Hero section | Stronger personal identity and first impression |
| SVG skill icons | Lightweight and visually consistent presentation |
| Technology tags | Clear identification of project technologies |
| Expandable project details | Additional information without excessive page clutter |
| Dynamic GitHub statistics | Real-time retrieval of public profile information |
| Back-to-top button | Improved navigation |
| Custom favicon | Consistent personal branding |

The design maintains a consistent blue and grey color palette while supporting responsive layouts and dark mode.

## 8. Responsive Design and Accessibility

The application uses CSS Grid, Flexbox, and media queries to support desktop, tablet, and mobile layouts.

Accessibility considerations include:

- Semantic HTML elements.
- Descriptive alternative text for project images.
- Labels for form inputs.
- Keyboard-accessible buttons and links.
- Visible keyboard focus indicators.
- ARIA attributes for expandable project details.
- Accessible labels for icon-only buttons.
- Status messages for API feedback.
- Reduced-motion support.
- Readable colors in both themes.

The Hero layout changes from two columns to a single column on smaller screens.

Skill cards and GitHub statistics also adapt to different screen widths.

## 9. Performance Optimization

The application uses several optimization techniques:

- Lightweight HTML, CSS, and JavaScript without additional frameworks.
- Lazy loading for project images.
- Inline SVG icons instead of external icon libraries.
- Reusable JavaScript functions.
- Passive scroll event handling.
- Removal of unnecessary files from the current repository.
- Optimized project image dimensions.
- A lightweight SVG favicon.

### Image Optimization

Lighthouse identified that the Java project image had unnecessarily large dimensions.

The image was resized while preserving its original aspect ratio.

| Measurement | Before | After |
|---|---:|---:|
| Width | 4000 px | 800 px |
| Height | 2500 px | 500 px |
| Total pixels | 10,000,000 | 400,000 |

This represents a 96% reduction in pixel count while maintaining suitable dimensions for the portfolio layout.

### Lighthouse Testing

Google Chrome Lighthouse was used to evaluate the publicly deployed application.

| Category | Final Mobile Test |
|---|---:|
| Performance | 100 |
| Accessibility | 100 |
| Best Practices | 100 |
| SEO | 100 |

Additional Lighthouse runs achieved performance scores of 97 and 99, while Accessibility, Best Practices, and SEO achieved 100.

Scores may vary depending on network conditions, device simulation, and external API response times.

## 10. Error Handling and Debugging

### GitHub API Errors

Both API integrations check whether HTTP responses are successful before processing the returned data.

The application displays user-friendly error messages when requests fail.

### Missing Favicon

During live website testing, Lighthouse reported a 404 error caused by a missing favicon.

The initial Best Practices score was 96.

A custom SVG favicon was created and linked in index.html. After redeployment, Lighthouse reported a Best Practices score of 100.

### Oversized Project Image

Lighthouse identified that the Java image was larger than its displayed dimensions.

The image was resized to reduce unnecessary resource usage.

### SVG Icon Rendering

An initial skill icon appeared as a solid black shape instead of an outlined icon.

The SVG styling was corrected using fill, stroke, and currentColor properties.

### Project Card Layout

Equal-height project cards were considered during development. However, independent card heights were retained to prevent neighboring cards from stretching unnecessarily when project details are expanded.

## 11. Deployment

The application is deployed using GitHub Pages.

Deployment configuration:

- Repository visibility: Public
- Deployment source: Deploy from a branch
- Branch: main
- Directory: / (root)
- Protocol: HTTPS

GitHub Pages publishes the application directly from the repository.

Changes committed and pushed to the publishing branch are automatically redeployed.

**Live URL:**

https://hajar1426.github.io/202333510-HajarAlboali-assignment4/

## 12. Local Setup Instructions

### Requirements

- A modern web browser.
- Git, if cloning the repository.
- A code editor or local development server.
- Internet access for GitHub API functionality.

No additional packages or frameworks are required.

### Installation

1. Clone the repository:

```bash
git clone https://github.com/Hajar1426/202333510-HajarAlboali-assignment4.git
```

2. Open the project folder in IntelliJ IDEA or another code editor.

3. Open index.html using a local development server.

4. View the application in a modern browser.

Alternatively, access the publicly deployed website without installing anything.

## 13. User Guide

### Navigating the Website

Use the navigation bar to access About Me, Skills, Projects, GitHub, and Contact.

The Hero section also provides quick links to Projects and Contact.

### Exploring Technical Skills

Select Skills from the navigation bar to view the technologies and tools presented in the portfolio.

### Searching for Projects

1. Navigate to Projects.
2. Enter a keyword such as SQL, Java, or Star.
3. Matching project cards will appear automatically.
4. Clear the search field to display all projects.

### Sorting Projects

1. Open the Sort Projects dropdown.
2. Select the preferred sorting option.
3. The displayed projects will be reordered automatically.

Searching and sorting can be used simultaneously.

### Viewing Project Details

1. Select View Project Details on a project card.
2. Read the additional project information.
3. Select Hide Project Details to collapse the information.

### Viewing GitHub Information

Navigate to the GitHub section.

The application automatically retrieves public repositories and profile statistics.

Select View on GitHub to open an individual repository.

An internet connection is required for this functionality.

### Changing the Theme

1. Select Dark Mode in the navigation bar.
2. The application switches to the dark theme.
3. Refreshing the page retains the selected preference.
4. Select Light Mode to restore the original appearance.

### Using the Contact Form

1. Navigate to Contact.
2. Enter a name, valid email address, and message.
3. Select Send Message.
4. The application validates the input and displays confirmation.

The form demonstrates client-side validation and does not deliver an actual message.

### Returning to the Top

Scroll down until the floating arrow button appears.

Select the button to return to the top of the website.

## 14. Functional Testing

The deployed application was tested to verify its main features.

| Test Case | Expected Result | Status |
|---|---|---|
| Navigation links | Correct sections are displayed | Passed |
| Hero buttons | Navigate to the correct sections | Passed |
| Skill icons | Render correctly | Passed |
| Project search | Displays matching projects | Passed |
| Project sorting | Reorders projects correctly | Passed |
| Combined filtering and sorting | Both operations work together | Passed |
| Expandable project details | Opens and closes independently | Passed |
| GitHub repositories | Public repositories appear | Passed |
| GitHub statistics | Profile counts appear | Passed |
| Dark mode | Theme changes correctly | Passed |
| Theme persistence | Preference survives page refresh | Passed |
| Contact validation | Invalid input is rejected | Passed |
| Back-to-top button | Returns the visitor to the top | Passed |
| Responsive layout | Adapts to different screen widths | Passed |
| Browser compatibility | Works in Safari and Chrome | Passed |
| Live deployment | Website is publicly accessible | Passed |

## 15. Code Quality and Version Control

The application separates HTML, CSS, JavaScript, images, and documentation into logical directories.

Meaningful variable names, reusable functions, consistent indentation, and comments support readability and maintainability.

Git and GitHub were used throughout development, with separate commits for major features and improvements.

AI-assisted code commits include attribution identifying the AI tool used.

Conversation logs and AI evidence ZIP files are excluded from the current repository contents and prepared separately for academic submission.

## 16. Known Limitations

- The contact form does not send real emails.
- GitHub API requests depend on internet connectivity and public API rate limits.
- Theme preferences are stored locally and are not synchronized across devices.
- GitHub Pages does not provide backend processing.
- Server-side cache policies are controlled by the hosting platform.
- Lighthouse scores can vary between test runs.

## 17. Future Improvements

Potential future extensions include:

- Integrating a functional contact form with a backend or email service.
- Adding more academic and personal projects.
- Including downloadable résumé functionality.
- Providing project screenshots and live demonstrations.
- Adding more advanced GitHub analytics.
- Improving API caching and retry behavior.

## 18. AI Integration

ChatGPT was used to assist with design suggestions, code generation, debugging, technical explanations, performance optimization, and documentation.

AI-generated suggestions were reviewed, adapted, and tested before integration.

Detailed AI usage information, artifact references, and the mandatory declaration are maintained in ai-usage-report.md.

## 19. Conclusion

Assignment 4 combines the functionality developed throughout the previous assignments into a professional, responsive, and publicly accessible portfolio.

The final application demonstrates web development skills, API integration, advanced JavaScript logic, persistent state management, responsive design, accessibility considerations, performance optimization, and responsible AI-assisted development.

The portfolio provides a foundation for presenting my academic achievements and continuing to develop my professional identity as a Software Engineering student.