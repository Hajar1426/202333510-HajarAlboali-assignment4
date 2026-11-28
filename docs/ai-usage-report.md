# AI Usage Report — Assignment 4

## 1. Introduction

This report documents my use of artificial intelligence throughout SWE 363 Assignment 4, the final stage of my personal portfolio web application.

AI tools assisted with professional design improvements, implementation of innovative features, debugging, performance optimization, documentation, code review, and presentation preparation.

## 2. AI Tools Used and Use Cases

### ChatGPT (GPT-6.2)

ChatGPT was used as a development assistant for:

- Understanding and organizing Assignment 4 requirements.
- Creating and configuring the Assignment 4 repository.
- Redesigning the Hero section.
- Implementing responsive layouts.
- Creating the Technical Skills section and SVG icons.
- Adding technology tags and expandable project details.
- Integrating dynamic GitHub profile statistics.
- Implementing the Back-to-top button.
- Configuring GitHub Pages deployment.
- Troubleshooting SVG icon rendering.
- Identifying and resolving the missing favicon error.
- Optimizing project image dimensions.
- Interpreting Lighthouse results.
- Preparing the README and technical documentation.
- Reviewing the presentation content and script.
- Preparing live demonstration guidance.
- Organizing AI evidence and drafting this report.

### Claude

Claude was used for:

- Reviewing the completed source code and documentation.
- Planning the final presentation.
- Generating presentation slides.
- Preparing the presentation script and technical explanations.

## 3. Benefits and Challenges

### Benefits

AI helped me divide the assignment into manageable development stages and understand the implementation of new features.

ChatGPT provided code suggestions and technical explanations that helped me implement interactive functionality while maintaining the existing website features.

AI assistance also helped improve the professional appearance of the portfolio, identify performance issues, and prepare comprehensive documentation.

Claude helped review the completed application and organize the final presentation into a clear explanation of the project, its architecture, features, challenges, and achievements.

### Challenges

Some AI-generated suggestions required adjustments before they worked correctly.

An initial SVG skill icon appeared as a solid black shape instead of an outlined icon. The issue was resolved by correcting the SVG fill and stroke properties.

The initial mobile Hero layout placed the profile graphic below the introduction. I preferred placing it above the introduction and adjusted the responsive CSS accordingly.

Equal-height project cards were suggested, but I decided to retain independent card heights because expanding one project would otherwise stretch the neighboring card unnecessarily.

During live website testing, Lighthouse identified a missing favicon that caused a 404 error. A custom SVG favicon resolved the issue, improving the Best Practices score from 96 to 100.

Lighthouse also identified an unnecessarily large Java project image. I resized it from 4000 × 2500 pixels to 800 × 500 pixels.

These challenges demonstrated that AI-generated suggestions require review, testing, and adaptation.

## 4. Learning Outcomes

Through this assignment, I learned how to:

- Create professional and responsive website layouts.
- Use CSS Grid, Flexbox, and media queries effectively.
- Embed and style SVG icons.
- Implement reusable JavaScript event handlers.
- Manage expandable content using DOM manipulation and ARIA attributes.
- Retrieve public profile statistics from an external REST API.
- Handle asynchronous API requests and failures.
- Implement scroll-based interactions.
- Respect reduced-motion preferences.
- Deploy a static website using GitHub Pages.
- Identify and resolve browser resource errors.
- Optimize image dimensions.
- Evaluate website quality using Lighthouse.
- Prepare technical documentation and a structured software demonstration.

## 5. Responsible AI Use and Modifications

I used AI as an assistant rather than accepting its suggestions without verification.

I reviewed the generated code, integrated it into my existing portfolio, and tested the functionality before committing changes.

I made design decisions based on the actual appearance and behavior of the website, including changing the mobile Hero layout and retaining independent project card heights.

The website was tested in Safari and Google Chrome across different screen widths.

I verified the functionality of project searching and sorting, expandable project details, GitHub integration, theme persistence, contact form validation, and the Back-to-top button.

The deployed website achieved 100/100 in all four categories during the final mobile Lighthouse test. Other test runs produced performance scores of 97 and 99.

AI-assisted implementation was credited in relevant Git commit messages.

I also reviewed the AI-generated presentation and prepared and recorded the demonstration of my application.

## 6. AI Usage Log

The following table identifies the AI conversations and generated artifacts used during Assignment 4.

| ID | Tool (Model) | Date | Purpose | Files Affected | What I Changed and How I Verified It |
|---|---|---|---|---|---|
| C01 | ChatGPT (GPT-6.2) | 2026-11-27–28 | Development, debugging, deployment, documentation and presentation guidance | Multiple files | Integrated suggestions and tested the application throughout development. |
| C02 | Claude | Verify actual date | Code review and presentation preparation | Source code, documentation and presentation | Reviewed the feedback and prepared the final presentation. |
| A01 | ChatGPT (GPT-6.2) | 2026-11-27–28 | Hero redesign | index.html, css/styles.css | Adjusted the mobile layout to display the HA graphic first and tested responsiveness. |
| A02 | ChatGPT (GPT-6.2) | 2026-11-28 | Technical Skills section and SVG icons | index.html, css/styles.css | Replaced repetitive text symbols with icons and corrected SVG rendering. |
| A03 | ChatGPT (GPT-6.2) | 2026-11-28 | Technology tags and expandable project details | index.html, css/styles.css, js/script.js | Retained independent card heights and tested expand/collapse behavior. |
| A04 | ChatGPT (GPT-6.2) | 2026-11-28 | Dynamic GitHub statistics | index.html, css/styles.css, js/script.js | Integrated the profile API and verified the displayed statistics. |
| A05 | ChatGPT (GPT-6.2) | 2026-11-28 | Back-to-top functionality | index.html, css/styles.css, js/script.js | Tested button visibility and scrolling behavior. |
| A06 | ChatGPT (GPT-6.2) | 2026-11-28 | Favicon and performance optimization | index.html, assets/images/ | Added a custom favicon, resized the Java image and evaluated Lighthouse results. |
| A07 | ChatGPT (GPT-6.2) | 2026-11-28 | Technical documentation and user guide | docs/technical-documentation.md | Reviewed the implementation details and committed the documentation. |
| A08 | ChatGPT (GPT-6.2) | 2026-11-28 | Final README | README.md | Reviewed project features, setup instructions and deployment information. |
| A09 | Claude | Verify actual date | Code and documentation review | Source code and documentation | Reviewed the feedback against the completed application. |
| A10 | Claude | Verify actual date | Presentation slides | presentation/slides.pdf | Reviewed the presentation content and exported the slides as PDF. |
| A11 | Claude and ChatGPT (GPT-6.2) | Verify actual dates | Presentation script and live demonstration guidance | presentation/demo-video.mp4 | Used the script and demonstration guidance to record the presentation. |
| A12 | ChatGPT (GPT-6.2) | 2026-11-28 | AI usage report | docs/ai-usage-report.md | Reviewed the report and matched its entries to the AI evidence. |

## 7. AI Usage Declaration

**Student Name:** Hajar Alboali  
**Student ID:** 202333510  
**Date:** 2026-11-28

I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

## 8. AI Evidence

The AI evidence is submitted separately through Blackboard as:

`202333510-HajarAlboali-assignment4-ai-evidence.zip`

The evidence contains:

- conversations/ — Complete, unedited AI conversations.
- artifacts/ — Original AI-generated code, documentation, review feedback, presentation slides and scripts before modifications.
- testing/ — Additional Lighthouse testing evidence.

The AI evidence ZIP and conversation logs are excluded from the current repository contents.