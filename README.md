# Marcell Juniar Wijaya — Personal Portfolio

An English-language portfolio for an Informatics undergraduate interested in software development and engineering, full-stack development, and data technologies.

## Technical focus

- Software Development & Engineering: development, design, testing, debugging, and maintenance.
- Full-Stack Application Development: application logic, mobile interfaces, and backend integration.
- Full-Stack Web Development: responsive interfaces, authentication, backend logic, and databases.
- Data & Database Systems: relational databases, data processing, and analysis.

## Toolkit

Project experience: Python, PHP, JavaScript, HTML5, CSS3, MySQL, Flask, Laravel, Git, and GitHub.

Currently learning and applying: Flutter, Dart, Supabase, Firebase, and Vercel for web application deployment.

## Projects

Flowlist, Compass Campus, and Bakery Store are existing academic web projects. Mobile Development Coursework and Campus App (SIAKAD) are ongoing work; their descriptions indicate development status rather than a completed production deployment.

## Local preview

Static HTML, CSS, and vanilla JavaScript. No build tools or package installation are required.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000.

## Structure

- `index.html`: content, metadata, and accessible project dialogs.
- `css/style.css`: layout, responsive design, and themes.
- `js/script.js`: navigation, theme persistence, project dialogs, and screenshot previews.
- `assets/images/`: project images, portraits, education logos, and local technology icons.
- `assets/cv/`: existing CV; update separately when the underlying resume changes.

## Content maintenance

Update academic data, CV, project status, and technology proficiency only when confirmed. Keep project cards and dialogs aligned. For additional project dialogs, use a unique `data-project="name"` on the button and `id="name-modal"` on a `dialog.project-modal`. Set `aria-controls` and `aria-labelledby` accordingly. Use real screenshots only and avoid publishing sensitive academic records.

The webpage references optimized WebP images while retaining original PNGs for compatibility with earlier versions. Newly added technology icons are from [Devicon](https://github.com/devicons/devicon); logos remain the property of their respective owners.

Before deployment, test desktop and mobile layouts, both themes, keyboard navigation, project dialogs, screenshot galleries, and local asset links. The site is hosted on [GitHub Pages](https://marwij505.github.io/).
