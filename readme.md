# Capstone 1 — Frontend Development & Portfolio Website

A frontend development capstone project focused on translating a visual design concept into a responsive website using **HTML, CSS, and Bootstrap**.

The project also demonstrates a design-to-development workflow that included creating wireframes and mockups using **Figma** and **Stitch**, developing a custom typography system, implementing the design using frontend technologies, evaluating the website using **Lighthouse**, and deploying the completed website through **GitHub Pages**.

As an additional initiative beyond the required capstone deliverables, I also developed a custom typography system with the assistance of **Claude AI**. I chose to create this system because I wanted a more structured and consistent approach to typography while designing and developing the website.

The primary focus of this capstone is the **frontend development process, responsive web design, and design implementation** rather than the project content presented within the website.

---

## Live Demo

The completed website was deployed using **GitHub Pages**.

**Live Website:** https://forensickchemist.github.io/frontend-capstone-portfolio/

**Source Code:** https://github.com/forensickchemist/frontend-capstone-portfolio

---

## Project Overview

Capstone 1 was an opportunity to apply the foundational frontend development skills I learned during my bootcamp and combine them with a structured UI/UX design workflow.

The project followed a design-to-development process, beginning with the planning and visual design stage before moving into frontend implementation.

The process included:

1. Creating wireframes and planning the website structure
2. Developing visual mockups
3. Establishing the visual direction and typography
4. Translating the designs into HTML
5. Styling the interface with CSS
6. Using Bootstrap for responsive layouts and components
7. Adding a favicon and completing the webpage's browser presentation
8. Testing and reviewing the website's quality
9. Auditing the website using Lighthouse
10. Investigating Lighthouse findings
11. Making targeted performance and best-practice improvements
12. Re-running Lighthouse audits to validate the changes
13. Deploying the completed website using GitHub Pages

The project demonstrates my ability to:

* Plan a webpage before development
* Create wireframes and mockups
* Translate design concepts into code
* Build responsive layouts
* Use Bootstrap's grid and responsive utilities
* Create custom CSS styling
* Organize styles using reusable CSS variables
* Develop a consistent typography system
* Implement responsive typography
* Consider different screen sizes and user preferences
* Evaluate a website using Lighthouse
* Investigate performance and best-practice findings
* Optimize frontend assets and reduce unnecessary third-party dependencies
* Iterate on a frontend implementation based on quality checks
* Deploy a static website using GitHub Pagesbn 

---

# Capstone Focus

The main focus of this project was **frontend development**.

The key areas of the capstone were:

### 1. HTML

I used HTML5 to structure the webpage and organize its content into distinct sections.

The page structure includes:

* Navigation
* Landing / Hero section
* Project showcase
* Technology and tools
* About section
* Contact section
* Footer

The website uses anchor-based navigation to allow users to move between sections of the single-page layout.

### 2. CSS

Custom CSS was used to develop the visual design and styling of the website.

The stylesheet includes:

* Custom color variables
* Typography variables
* Responsive font sizing
* Layout styling
* Spacing
* Buttons
* Cards
* Navigation styling
* Hover effects
* Responsive behavior
* Dark-mode preference support

The project uses CSS custom properties to centralize design decisions and make the visual system easier to maintain.

For example, colors and typography are defined as reusable variables rather than repeatedly hardcoding the same values throughout the stylesheet.

### 3. JavaScript
JavaScript is included as part of the frontend technology stack and supports the interactive behavior of the portfolio.

The project was developed primarily as a static frontend website, with HTML and CSS forming the core of the visual implementation and Bootstrap supporting responsive layouts and components.

### 4. Bootstrap

Bootstrap was used to support the development of a responsive frontend.

Bootstrap was primarily used for:

* Responsive grid layouts
* Navigation
* Responsive navbar behavior
* Buttons
* Cards
* Form components
* Responsive spacing utilities
* Layout utilities

The project combines Bootstrap's built-in functionality with custom CSS to achieve the desired visual design.

Rather than relying entirely on Bootstrap's default appearance, I used custom CSS to create a more personalized visual identity for the website.

### 5. Favicon

As part of the frontend development requirements, a favicon was added to the website.

The favicon provides a recognizable visual identity for the webpage when displayed in a browser tab or saved as a bookmark.

Adding the favicon was also part of completing the overall webpage presentation and ensuring that the website included the expected elements of a finished frontend project.

---

# Design Process

The project followed a design-to-development workflow that considered responsive layouts from the early planning stages.

```text
Design Planning
      ↓
Responsive Wireframes
      ↓
Responsive Mockups
      ↓
Typography & Visual System
      ↓
HTML Structure
      ↓
CSS Styling
      ↓
Bootstrap Integration
      ↓
Responsive Implementation
      ↓
Favicon Implementation
      ↓
Lighthouse Audit
      ↓
Performance & Best-Practice Optimization
      ↓
Refinement
      ↓
GitHub Pages Deployment
```

The wireframes and mockups were created for small, medium, and large screen sizes. This allowed the responsive behavior and layout changes to be considered during the design stage before the website was implemented in HTML, CSS, and Bootstrap.

The goal was to explore how the same website structure and visual design could adapt across different viewport sizes and then translate those design decisions into a functional responsive frontend.

---

## Wireframing

I used **Figma** and **Stitch** as part of the design and planning process.

The wireframing stage allowed me to establish the overall structure of the website before beginning the frontend implementation.

The wireframes were developed for three different screen-size categories:

* **Small** — mobile-oriented layout
* **Medium** — tablet-oriented layout
* **Large** — desktop-oriented layout

Creating wireframes across these three sizes helped me consider responsive behavior before writing the HTML and CSS.

The wireframes helped define:

* Page hierarchy
* Section placement
* Navigation structure
* Content layout
* Component positioning
* Spacing
* Responsive layout changes
* How content would adapt between small, medium, and large screens

This stage helped reduce the need to make major structural decisions while writing the actual HTML and CSS.

The wireframe files and related design resources are included in the repository.

---

## Mockups

After developing the initial wireframes, I created visual mockups to explore the appearance and visual direction of the final website.

The mockups were also designed across small, medium, and large screen sizes.

This allowed me to visualize how the final interface would adapt across different viewport sizes before beginning the frontend implementation.

The mockup process allowed me to work through:

* Typography
* Color choices
* Visual hierarchy
* Spacing
* Component appearance
* Section layouts
* Navigation behavior
* Responsive layout changes
* Overall visual consistency

The three viewport categories provided visual references for the frontend implementation:
* **Small** — focused on mobile screen layouts
* **Medium** — focused on intermediate or tablet-sized layouts
* **Large** — focused on desktop layouts

The mockups served as visual references when translating the design into HTML and CSS.

The completed mockup and wireframe documents are included in the repository as part of the project's design documentation.

---

## Custom Typography System

One of the additional design decisions I made during this project was to create a custom typography system.

This was **not a requirement of the Capstone 1 project**.

I decided to create one because I wanted a more systematic approach to typography rather than selecting font sizes individually while designing and coding each section.

I used **Claude AI** as a supporting tool to help develop and organize the typography system.

The resulting system includes reusable CSS variables for different text roles, including:

* Display text
* Headings
* Body text
* UI text
* Labels
* Code-style text

The project also uses responsive typography through CSS `clamp()` values, allowing selected text sizes to scale based on the viewport width.

For example:

```css
--text-display-xl: clamp(32px, 6vw, 64px);
--text-heading-xl: clamp(22px, 3.5vw, 36px);
--text-body-lg: clamp(16px, 1.5vw, 18px);
```

This approach helped me maintain greater consistency across the design and made it easier to adjust the visual hierarchy of the website.

The typography documentation is included in the project repository.

---

# Responsive Design

Responsive design was an important part of both the design and frontend implementation process.

Rather than designing only for a single screen size, the wireframes and mockups were created for small, medium, and large views.

This allowed responsive considerations to be addressed during the design stage before implementation.

The frontend was then developed using Bootstrap's responsive grid system together with custom CSS to translate these design decisions into a functional responsive website.

Responsive considerations were applied to:

* Navigation
* Hero section
* Project cards
* Technology and tool displays
* About section
* Contact section
* Footer
* Buttons and interactive elements
* Typography
* Spacing and layout

Bootstrap's responsive utilities were combined with custom media queries to adjust specific elements for smaller screens.

The design-to-development process therefore followed the progression:

```text
Small / Medium / Large Wireframes
        ↓
Small / Medium / Large Mockups
        ↓
HTML Structure
        ↓
CSS + Bootstrap Implementation
        ↓
Responsive Frontend
```
This approach allowed me to consider how the interface should behave across different viewport sizes before translating those decisions into code.

---

# Responsive Typography

The custom typography system uses CSS `clamp()` to allow selected text elements to scale according to the viewport size.

This provides more flexible typography across different screen sizes and helps maintain visual hierarchy without requiring separate font-size declarations for every breakpoint.

The typography system was designed to create consistent relationships between:

* Display text
* Headings
* Body content
* Labels
* UI elements

This was part of my effort to make the design process more systematic and easier to maintain.

---

# Dark Mode Preference Support

The project includes a CSS `prefers-color-scheme: dark` implementation.

This allows the website to respond to the user's operating system or browser color-scheme preference.

The dark-mode implementation was handled through CSS rather than a JavaScript-based theme switcher.

The project uses CSS variables to override selected colors when the user's preferred color scheme is dark.

---

# Lighthouse Audit and Quality Checks

As part of the development process, we were encouraged to evaluate our websites using **Lighthouse** and review the resulting scores.

The purpose of this process was to identify areas where the website could be improved and to make necessary adjustments based on the Lighthouse audit results.

The audit provided an opportunity to review the website across several categories, including:

* Performance
* Accessibility
* Best Practices
* SEO

Lighthouse was used as an additional quality-checking tool alongside visual inspection and responsive testing.

After reviewing the audit results, necessary adjustments were made where applicable to improve the overall quality, accessibility, performance, and user experience of the website.

## Lighthouse Scores

The final Lighthouse scores will be documented below.

| Category       |           Score |
| -------------- | --------------: |
| Performance    | **[Add score]** |
| Accessibility  | **[Add score]** |
| Best Practices | **[Add score]** |
| SEO            | **[Add score]** |

**Lighthouse Audit Date:** *[Add date]*

**Tested URL:** *[Add GitHub Pages URL]*

> **Note:** Lighthouse scores can vary depending on the testing environment, device configuration, network conditions, and other factors. The scores documented here represent the results from the audit performed for this project.

### Improvements Made After Lighthouse Review

The following improvements were made based on the Lighthouse audit:

* *[Add improvement]*
* *[Add improvement]*
* *[Add improvement]*

*If no significant changes were required for a particular category, this section can be updated to explain that the audit was reviewed and the existing implementation was retained.*

---

# Technology Stack

## Frontend

* HTML5
* CSS3
* Bootstrap 5
* JavaScript

## Design & Prototyping

* Figma
* Stitch

## AI-Assisted Design Support

* Claude AI

Claude AI was used as a supporting tool during the development of my custom typography system.

The typography system was an additional initiative I introduced to improve my design workflow and was not part of the required Capstone 1 deliverables.

## Fonts

The project uses Google Fonts, including:

* IBM Plex Mono
* Manrope
* Inter

## Deployment

* GitHub Pages

---

# Custom Design System

The CSS includes reusable design variables for:

* Font families
* Font sizes
* Colors
* Backgrounds
* Text colors
* Borders
* Surfaces

This creates a more consistent design system and makes future design changes easier to manage.

The project uses CSS custom properties to define the visual language of the website in a centralized location.

The typography system also uses responsive `clamp()` values to provide flexible font sizing across different viewport sizes.

---

# Project Showcase Content

The website includes a project showcase section containing several project cards.

The content currently presented in this section is primarily intended as **placeholder content and a demonstration of the portfolio layout**.

The purpose of this section during Capstone 1 was to demonstrate how project information could be presented within the website design.

The individual projects and their detailed documentation are **not the primary focus of this capstone** and will be developed, documented, and linked more thoroughly in future projects.

The project showcase currently includes placeholder entries representing different types of work, such as:

* API documentation
* Full-stack web applications
* UI/UX mockups
* Interactive prototypes
* Technical coursework

Future improvements may include:

* Replacing placeholder content with completed projects
* Adding project-specific GitHub repositories
* Adding live demo links
* Adding detailed project case studies
* Including project screenshots
* Documenting technical challenges and solutions
* Adding project technology stacks
* Adding individual project pages

---

# Repository Structure

```text
.
├── index.html
├── index.css
├── images/
│   └── 2026 wb transparent/
│       └── 6.svg
├── wireframes and mockups/
│   ├── Figma wireframe and mockup link.txt
│   ├── Capstone Mockup.pdf
│   └── Capstone Wireframe.pdf
└── typography system/
    └── HTML Typography System
```

### `index.html`

Contains the main HTML structure and content of the portfolio website.

### `index.css`

Contains the custom CSS styling, including:

* Design tokens
* Typography system
* Color system
* Layout styles
* Component styling
* Responsive behavior
* Dark-mode preference styles

### `images/`

Contains local visual assets used by the project, including the website logo and other project images where applicable.

### `wireframes and mockups/`

Contains design documentation created during the planning and design stage of the project.

This folder includes:

* Figma wireframe and mockup references
* Capstone wireframe
* Capstone mockup

### `typography system/`

Contains the custom typography system documentation created as an additional design initiative during the project.

---

# Deployment

The completed frontend project was deployed using **GitHub Pages**.

GitHub Pages was used to make the static website publicly accessible through a live URL.

The deployment reflects the project's frontend-focused scope and provides a live demonstration of the completed implementation.

## Deployment Workflow

```text
Local Development
      ↓
HTML / CSS / Bootstrap Implementation
      ↓
Lighthouse Review & Refinement
      ↓
GitHub Repository
      ↓
GitHub Pages
      ↓
Public Website
```

The GitHub Pages deployment allows the completed project to be accessed online and provides a live demonstration of the frontend implementation.

---

# Key Learning Outcomes

Through this capstone, I gained practical experience in connecting the different stages of frontend development—from planning and visual design to implementation, quality checking, and deployment.

Key learning outcomes include:

* Structuring webpages with HTML5
* Styling interfaces with CSS3
* Building responsive layouts with Bootstrap
* Combining Bootstrap with custom CSS
* Creating reusable CSS custom properties
* Developing responsive typography
* Using CSS media queries
* Implementing dark-mode preferences
* Creating wireframes and mockups using Figma and Stitch
* Translating designs into frontend code
* Maintaining visual consistency across a webpage
* Adding a favicon as part of a complete frontend implementation
* Organizing frontend project files
* Using Lighthouse to audit a website
* Reviewing performance, accessibility, best practices, and SEO considerations
* Making frontend improvements based on audit results
* Deploying a static website using GitHub Pages
* Using AI tools as part of a development and design workflow

The project also helped me understand the importance of planning the interface before development and using a consistent design system to make frontend implementation more structured.

---

# What I Learned About the Design-to-Code Process

One of my key takeaways from this project was learning that frontend development is not only about writing HTML and CSS.

The design process has a direct impact on the quality and efficiency of the implementation.

Creating wireframes and mockups first gave me a clearer understanding of:

* How the page should be structured
* How users would navigate the website
* How content should be organized
* How visual hierarchy should work
* How components should be presented

Developing the custom typography system also showed me the value of establishing design rules early rather than making individual styling decisions throughout the development process.

Using Lighthouse introduced another important part of the workflow: evaluating the website after implementation and using audit results to identify potential areas for improvement.

This experience helped me become more intentional about the relationship between **design, usability, responsiveness, accessibility, performance, and code**.

---

# Future Improvements

As this project evolves beyond the original capstone requirements, I plan to:

* Replace placeholder project content with completed projects
* Add live project demonstrations
* Link projects to their GitHub repositories
* Create detailed project case studies
* Improve accessibility
* Optimize images and external assets
* Connect the contact form to a backend or form-handling service
* Improve SEO and metadata
* Add a downloadable resume
* Continue refining the visual design system
* Improve the website's performance
* Continue maintaining and improving the GitHub Pages deployment
* Explore alternative deployment and hosting workflows in future projects

---

# Author

**Fritzy Cabalhin**

Junior Web Developer focused on building responsive and user-focused web interfaces.

This project represents my **Capstone 1 work** and demonstrates my foundational experience in:

* Frontend development
* Responsive web design
* UI/UX planning
* Wireframing and mockup development
* Design system creation
* Translating visual designs into functional webpages
* Frontend quality evaluation
* Static website deployment

---

## License

This project was created as part of my web development bootcamp Capstone 1 project and is maintained as part of my personal developer portfolio.
