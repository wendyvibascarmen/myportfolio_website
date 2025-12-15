📌 Project Overview

This project is a responsive personal portfolio website built using HTML, Tailwind CSS, and JavaScript. It features a modern animated gradient background, glassmorphism UI, floating animations, and dynamic customization through JavaScript configuration.

The website showcases:

Personal branding (name & tagline)

About Me section

Featured projects

Contact call-to-action

It is designed to be visually engaging, interactive, and easy to customize.

🛠️ Technologies Used

HTML5 – Structure and content

Tailwind CSS (CDN) – Utility-first styling and responsive layout

Custom CSS – Animations and glassmorphism effects

JavaScript – Dynamic content updates and interactivity

🎨 Design Features

Animated Gradient Background – Smooth color transitions using CSS keyframes

Glassmorphism Effect – Semi-transparent cards with blur effects

Floating Animation – Subtle motion to enhance visual appeal

Responsive Grid Layout – Adapts across mobile, tablet, and desktop

Hover Effects – Interactive scaling on project cards and buttons

📂 Project Structure
index.html

All code (HTML, CSS, and JavaScript) is contained in a single file for simplicity.

⚙️ JavaScript Functionality (Coding Explanation)
1. Default Configuration

A defaultConfig object stores default values such as:

Background gradient colors

Text colors

Button styles

Portfolio text content

Font family and base font size

This allows easy customization and future scalability.

2. Dynamic Configuration Updates

The function:

onConfigChange(config)

Handles real-time updates to:

Background gradients

Glass card colors

Text content (name, tagline, about text, button label)

Font family and font size

This ensures the UI updates automatically whenever configuration values change.

3. Styling & Font Control

JavaScript dynamically applies:

Font family across headings, paragraphs, and buttons

Scaled font sizes based on a base value

Color updates without modifying Tailwind classes

4. Contact Button Interaction

When the Contact Me button is clicked:

A temporary notification appears

Displays the message: “Contact form coming soon! 📧”

Automatically fades out after a few seconds

This provides feedback without navigating away from the page.

📱 Responsive Design

Mobile-first approach

Tailwind utility classes ensure smooth scaling

Grid layout adjusts automatically based on screen size

🚀 How to Use

Open the index.html file in any modern web browser

Customize text, colors, and fonts inside the defaultConfig object

Replace project titles and descriptions with real work

Optionally link the contact button to an email or contact form

✨ Future Improvements

Add real project links

Integrate a working contact form

Include social media icons

Add dark/light theme toggle

## LINK:
https://wendyvibascarmen.github.io/myportfolio_website/
