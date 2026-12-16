# Community Science Museum

![Community Science Museum homepage](images/readme-screenshot.webp)

A responsive, multi-page website for a fictional science museum, made for children aged 6–15 and their families.

[View the live site](https://pauladerderian.github.io/sm1-p.derderian/)

## Description

This website was built as Semester Project 1 in my Front-End Development studies at Noroff. I designed it in Figma and built it with HTML and CSS only.

The site tells visitors about the museum's exhibitions, events and services, and helps them plan their visit. The design is child-friendly and accessible, with a focus on clarity and easy navigation.

Main features:

- Mobile-first responsive design (mobile, tablet and desktop)
- CSS-only burger menu with dropdown navigation
- Semantic HTML5 structure
- Accessibility considerations (WCAG): skip link, visible focus styles, alt text, labelled form fields
- Valid HTML and CSS (W3C)
  **Note on validation:** all pages pass the W3C HTML validator with no errors or warnings. The validator shows some "Info" messages about trailing slashes on void elements (for example `<meta ... />`). These are added automatically by Prettier, my code formatter, and have no effect on how the page works, so I chose to keep them.
- Fun "Did you know...?" facts with illustrated characters on every page

### Pages

- **Home:** hero section, events this week, exhibitions and a fun fact
- **Plan Your Visit:** location, free entry, school trips and guided tours
- **At the Museum:** services, accessibility and facilities
- **Exhibitions:** overview of the current exhibitions
- **Contact Us:** contact form with confirmation page
- **Coming Soon:** placeholder page with newsletter signup
- **Confirmation / Newsletter Confirmation:** confirmation pages after sending a form

### Improvements (Portfolio 1)

For my portfolio, I reviewed the project again, used my teacher's feedback and focused on accessibility, cleaner code and a more modern design.

**Based on teacher feedback:**

- Removed the unnecessary `aria-label` on the menu label (it already has visible text)
- Fixed a broken link to the contact page
- Moved the stylesheet into a `css/` folder
- Compressed the hero image from 628 KB to 69 KB (WebP)
- Used colour more boldly: yellow for all buttons, green for card headers

**My own improvements:**

- Added visible focus styles for keyboard users
- Gave the search field an accessible name
- Made page titles consistent
- Removed tracked `.DS_Store` files
- Modernised all cards: soft shadows, no borders, rounded corners and a hover effect
- Gave all cards the same structure (green header, content, yellow button) so the design is consistent across pages
- Rebuilt the Plan Your Visit cards so only the button is a link, with clear text like "Book a school trip"
- Added the exhibitions and "Did you know...?" section to every page, and showed exhibition topics as pills
- Refactored the CSS following DRY: colour variables, shared rules, no duplicate selectors and no `!important`

## Built With

- HTML5
- CSS3
- [Figma](https://www.figma.com/) for the design

No JavaScript, frameworks or libraries were used.

## Getting Started

### Installing

1. Clone the repo:

```bash
git clone https://github.com/pauladerderian/sm1-p.derderian.git
```

2. No dependencies to install. The project uses plain HTML and CSS.

### Running

Open `index.html` in your browser, or use the Live Server extension in VS Code.

## Contributing

This is a school project, so I'm not taking contributions. Feedback is very welcome though. Feel free to open an issue or contact me.

## Contact

[My front-end portfolio](https://pauladerderian.github.io/your-portfolio-repo/)

[My UX/UI portfolio](https://pauladerderian.com)

[My LinkedIn page](https://www.linkedin.com/in/pauladerderianjuarez/)

## Acknowledgments

- My teachers at Noroff for their feedback.
- AI use:
    - ChatGPT (April 2026): helped simplify the copy for the website.
    - Figma AI (April 2026): generated the characters for the "Did you know...?" section.
    - Claude (April–May 2026): guidance on CSS layout and responsive design, and help debugging HTML and Git errors.
    - Claude (December 2026): helped me review the project for my portfolio improvements, polished the CSS and test the changes.
