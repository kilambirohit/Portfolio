Rohit – Personal Portfolio Website
A clean, warm, and professional portfolio website built with plain HTML & CSS. No frameworks, no dependencies — just one file.

🚀 Getting Started

Download index.html
Open it in any browser — it works immediately, no setup needed


✏️ How to Edit
Open index.html in any text editor (VS Code recommended).
Your name & nav
Search for Rohit and replace with your full name if needed.
Hero section
Find the <!-- HERO --> section and update:

The tagline/subtitle text
The badge text (e.g. "Open to remote opportunities")

About me
Find the <!-- ABOUT --> section and update:

The two paragraphs with your own bio
Location, availability details in .meta-item blocks
Your links (GitHub, LinkedIn, Kaggle) — replace href="#" with your real URLs

Skills
Find the <!-- SKILLS --> section:

Edit the <span class="tag"> items inside each skill card
To add a new skill category, copy a full .skill-card block and paste it

Projects
Find the <!-- PROJECTS --> section:

Fill in the project title, description, tools used, and link for each card
To add more projects, copy a full .project-card block and paste it
Change project-type badge text to match: Academic project / Personal project / Thesis / Research / Freelance

Education
Find the <!-- EDUCATION --> section:

Update dissertation title inside .edu-detail
To add your Bachelor's degree, copy the .edu-card block and fill it in
To add certifications, uncomment the example block at the bottom of the section

Contact form
The form is static by default. To make it send real emails for free:

Go to formspree.io and create a free account
Create a new form and copy your form ID
In index.html, find the <form> tag and change:
