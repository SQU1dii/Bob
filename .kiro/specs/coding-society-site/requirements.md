# Requirements Document

## Introduction

A responsive multi-page website for a campus club called "Coding Society", built with HTML5, CSS3, and JavaScript. The site comprises four pages: Home, About, Events, and Join/Contact. It must meet accessibility, responsiveness, and code-quality standards suitable for academic assessment.

## Glossary

- **Site**: The complete Coding Society multi-page website.
- **User**: Any visitor browsing the website.
- **Nav**: The primary navigation bar present on every page.
- **Hero**: The full-width banner section at the top of the Home page.
- **Event_Card**: A UI component displaying a single event's title, description, date, and location.
- **Join_Form**: The signup/contact form on the Join page.
- **Validator**: The client-side JavaScript module responsible for form validation.
- **Hamburger_Menu**: The mobile navigation toggle button.

---

## Requirements

### Requirement 1: Site-Wide Navigation

**User Story:** As a user, I want consistent navigation on every page, so that I can move between pages without confusion.

#### Acceptance Criteria

1. THE Site SHALL include a `<header>` containing a `<nav>` element on every page.
2. THE Nav SHALL contain links to Home, About, Events, and Join pages with meaningful link text.
3. THE Nav SHALL mark the current page's link with `aria-current="page"`.
4. WHEN a user activates the Hamburger_Menu on a viewport ≤ 767px, THE Nav SHALL toggle the visibility of the navigation links.
5. WHILE the viewport is ≥ 768px, THE Nav SHALL display all navigation links inline without requiring the Hamburger_Menu.
6. THE Nav SHALL include a visible skip-to-main-content link as the first focusable element on every page.
7. THE Site SHALL include a `<footer>` with copyright text and quick links on every page.

---

### Requirement 2: Home Page

**User Story:** As a user, I want an engaging home page, so that I can quickly understand what the Coding Society is about and how to join.

#### Acceptance Criteria

1. THE Home page SHALL contain a Hero section with an `<h1>` heading, a club slogan, a short description, and a "Join the Club" call-to-action button linking to the Join page.
2. THE Home page SHALL contain a section highlighting at least three upcoming events using Event_Card components.
3. THE Home page SHALL contain a statistics strip displaying at least four club statistics (e.g., members, events, projects, years active).
4. THE Home page SHALL contain a "Why Join Us?" section with at least three feature cards describing club benefits.
5. WHEN a user activates the "Join the Club" button, THE Site SHALL navigate the user to the Join page.

---

### Requirement 3: About Page

**User Story:** As a user, I want to learn about the club's mission, activities, and leadership, so that I can decide whether to join.

#### Acceptance Criteria

1. THE About page SHALL contain a section describing the club's mission and vision using semantic `<section>` elements.
2. THE About page SHALL contain a section listing at least four learning areas (e.g., Web Development, AI, Cybersecurity, Hackathons).
3. THE About page SHALL contain a team/leadership section with at least four member cards, each including a name, role, and avatar image with descriptive `alt` text.
4. THE About page SHALL contain at least one image of coding activities with descriptive `alt` text.

---

### Requirement 4: Events Page

**User Story:** As a user, I want to browse upcoming and past events, so that I can plan my participation.

#### Acceptance Criteria

1. THE Events page SHALL display events using Event_Card components, each showing a title, description, date, and location.
2. THE Events page SHALL provide tab controls labelled "Upcoming Events" and "Past Events" to filter the event list.
3. WHEN a user activates a tab, THE Events page SHALL display only the Event_Cards belonging to that tab and hide the others.
4. THE Events page SHALL contain at least three upcoming events and at least two past events.
5. THE tab controls SHALL use `role="tab"`, `aria-selected`, and `aria-controls` attributes for accessibility.

---

### Requirement 5: Join / Contact Page

**User Story:** As a user, I want to sign up for the club via an accessible form, so that I can express my interest without needing a backend.

#### Acceptance Criteria

1. THE Join page SHALL contain a Join_Form with fields for: Full Name, Email Address, Course/Department, Interest Area (checkbox group: Web Dev, AI, Cybersecurity, Data Science, Other), and Message.
2. THE Join_Form SHALL associate every input with a visible `<label>` element using `for`/`id` pairing.
3. WHEN a user submits the Join_Form with one or more empty required fields, THE Validator SHALL display an inline error message adjacent to each invalid field without reloading the page.
4. WHEN a user submits the Join_Form with an incorrectly formatted email address, THE Validator SHALL display an inline error message indicating the expected format.
5. WHEN a user submits the Join_Form with all fields valid, THE Validator SHALL display a success confirmation message and reset the form.
6. IF a field that previously showed an error is corrected by the user, THEN THE Validator SHALL remove the error message for that field.

---

### Requirement 6: Semantic HTML & Accessibility

**User Story:** As a user relying on assistive technology, I want the site to use semantic markup, so that I can navigate and understand content effectively.

#### Acceptance Criteria

1. THE Site SHALL use semantic HTML5 elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` on every page.
2. THE Site SHALL maintain a correct heading hierarchy (`h1` → `h2` → `h3`) with exactly one `<h1>` per page.
3. THE Site SHALL provide descriptive `alt` text for every informational image; decorative images SHALL use `alt=""`.
4. THE Site SHALL achieve sufficient colour contrast (minimum 4.5:1 for normal text) between foreground text and background colours.
5. THE Site SHALL be fully operable via keyboard navigation with visible focus indicators on all interactive elements.

---

### Requirement 7: Responsive Layout

**User Story:** As a user on any device, I want the layout to adapt to my screen size, so that the site is usable on mobile, tablet, and desktop.

#### Acceptance Criteria

1. THE Site SHALL use a mobile-first CSS approach with a base layout targeting viewports ≤ 480px.
2. THE Site SHALL apply a tablet breakpoint at ≥ 768px adjusting grid columns and navigation layout.
3. THE Site SHALL apply a desktop breakpoint at ≥ 1024px expanding grids to their maximum column count.
4. THE Site SHALL use CSS Flexbox and/or CSS Grid for all multi-column layouts.
5. WHILE the viewport is ≤ 767px, THE Site SHALL display the Hamburger_Menu and hide the inline navigation links.

---

### Requirement 8: JavaScript Interactivity

**User Story:** As a developer reviewing the code, I want JavaScript to be unobtrusive and well-organised, so that the site remains maintainable.

#### Acceptance Criteria

1. THE Site SHALL load all JavaScript from a single external file (`js/script.js`) with no inline `onclick` or `onsubmit` attributes in HTML.
2. THE Hamburger_Menu SHALL toggle a CSS class to show/hide the navigation links without a page reload.
3. THE Events page tab controls SHALL switch visible tab panels using JavaScript without a page reload.
4. THE Validator SHALL validate the Join_Form on submit and on individual field blur events.
5. THE Site SHALL produce no errors in the browser console during normal operation.

---

### Requirement 9: Code Quality & Project Structure

**User Story:** As a developer, I want the project to follow a clean structure with commented code, so that it is easy to maintain and assess.

#### Acceptance Criteria

1. THE Site SHALL organise files as: `index.html`, `about.html`, `events.html`, `contact.html`, `css/style.css`, `js/script.js`, `images/`, `README.md`.
2. THE Site SHALL include a `README.md` with project description, setup instructions, image credits, and technology stack.
3. THE `css/style.css` file SHALL include section comments grouping related rules.
4. THE `js/script.js` file SHALL include inline comments explaining each major function.
5. THE Site SHALL use copyright-free images and icons with credits documented in `README.md`.
