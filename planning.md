# Project Planning - Portfolio Website

## 1. Purpose of the Website
I am building this portfolio website for my Web Authoring assignment (5N1910) at Dublin College Dundrum. My goal is to show what I have learned about HTML5 and CSS3 by creating a clean, multi-page website about myself, my studies, and my coursework projects.

## 2. Target Audience
- **My Teacher (Joshua Aaron):** To check my HTML structure, external CSS styling, responsive layout, and GitHub repository organization.
- **Future Universities and Employers:** To see my practical coding skills as I work toward studying computer science at university.
- **Classmates:** To share my progress and connect on coding projects.

## 3. What Each Page Will Have
- **index.html (Home):** My main landing page with a short intro about me, what I am studying at Dublin College Dundrum, my basic tech skills, and a direct email link.
- **about.html (About Me):** More details about my background, why I started learning web development, a bulleted list of technologies I am learning, and my goal to graduate from college, go to university, and work as a software engineer at Google.
- **projects.html (Projects & Contact):** A data table showing my coursework projects and their status, an ordered list of my step-by-step study plan, and a contact form where visitors can enter their name, email, date, and a message.

## 4. Design Decisions
- **Colors:** I changed the starter colors in `:root` to a dark monochrome palette (`#161616`, `#2d2d2d`, and `#5f5f5f`) with clean white (`#ffffff`) and light gray (`#f8f9fa`) section backgrounds. I checked the contrast so white text on dark buttons and dark text on light backgrounds are easy to read.
- **Fonts:** I kept a clean system sans-serif font stack because it loads fast and looks readable on both desktop and mobile screens.
- **Layout:** All content sits inside a centered `.container` (`max-width: 1200px`) using rounded cards, a structured table, and clear spacing between sections.

## 5. Navigation Structure
I used a sticky navigation bar (`<nav id="main-nav">`) at the top of all three pages with links to Home, About, Projects, Skills, and Contact. Keeping the exact same menu on every page makes it easy for users to move around the site or jump directly to specific sections.

## 6. Wireframe / Layout Sketch
Before building the pages, I created a digital wireframe to plan where each block goes:
- **Top:** Sticky header with my name on the left and menu links on the right.
- **Upper Banner:** Main page heading and intro text.
- **Main Content:** Cards with text and images, plus a table and contact form on the third page.
- **Bottom:** Simple footer with copyright info.

![Digital layout wireframe](images/wireframe.png)

## 7. Tools and Technologies
- HTML5 and CSS3
- Visual Studio Code (for writing and editing code)
- Git and GitHub / GitHub Pages (for version control and hosting the live site)
- Chrome and Safari Developer Tools (for testing mobile screen sizes)

## 8. Evolution of HTML and CSS
HTML was created by Tim Berners-Lee in the early 1990s as a simple markup language to link text documents on the web using basic tags like headings, paragraphs, and links. In earlier versions like HTML 4.01, developers often used HTML attributes and tables to control how pages looked, which mixed content with design. Later, HTML5 became the standard (in 2014) and introduced semantic tags like `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>`, along with better form inputs and accessibility support.

CSS (Cascading Style Sheets) was introduced in 1996 (CSS1) so developers could separate visual styling (colors, fonts, layout) from HTML structure using external `.css` files. CSS2 added positioning features, and CSS3 introduced modern tools like Flexbox, CSS variables, rounded corners (`border-radius`), smooth hover transitions, and `@media` queries for responsive mobile design.

**Sources:**
- The Odin Project: https://www.theodinproject.com/paths/foundations/courses/foundations
- web.dev (Google): https://web.dev/learn/html
- MDN Web Docs: https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website


## 9. Explanation of 4 HTML Tags I Used
1. **`<nav>`:** Used for the main menu bar at the top of all three pages. Adding `aria-label="Main"` helps screen readers recognize the main site navigation.
2. **`<table>` (with `<caption>`, `<tr>`, `<th>`, `<td>`):** Used on `projects.html` to organize my coursework projects into clear rows and columns with a descriptive caption.
3. **`<form>` (with `<label>` and `<input>`):** Used on `projects.html` so visitors can submit their name, email, date, and message. Connecting each `<label for="...">` to an input `id` improves accessibility and usability.
4. **`<figure>` and `<figcaption>`:** Used to group each image (`<img>`) with a short caption underneath explaining what the picture shows.

## 10. Explanation of 4 CSS Properties & Techniques I Used
1. **`display: flex`:** Used in `.header-content` to place my logo on the left and the navigation links on the right in one clean row.
2. **Link Pseudo-Classes (`a:link`, `a:visited`, `a:hover`, `a:active`):** Used on `#main-nav a` so users see visual feedback when hovering over or clicking links.
3. **`border-radius` & `box-shadow`:** Used on cards, tables, and form inputs to round the corners slightly and add subtle depth.
4. **`@media (max-width: 768px)` & `@media (max-width: 480px)`:** Used to adjust font sizes, container padding, and layout stacking so the website works well on phones and tablets.

## 11. Attribution
- The initial two-page starter structure and base CSS reset were adapted from the course tutorial repository (`portfolio_wad` / [dewlab](https://github.io)).
- All personal content, custom dark color variables, the third page (`projects.html`), the data table, the contact form, and additional CSS rules were created by me.
