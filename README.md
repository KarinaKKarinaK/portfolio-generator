# Project Overview

## Core Functionality You MUST Implement

- **Resume Upload:** Accept PDF, DOCX, or TXT CV/resume files.
- **Resume Parsing:** Extract structured data like name, contact, skills, experience, education, links, and projects.
- **Portfolio Generation:** Build a new website using parsed data (homepage, about, projects/work, contact, skills, etc.).
- **Template Selection:** Let the user pick from a set of themes/layouts and preview the result.
- **Export/Publish:** Allow export as ZIP, one-click deploy to Vercel/Netlify/GitHub Pages, or direct HTML/CSS export.
- **Site Customization:** Editable fields for text, project descriptions, photo, links, etc.; simple WYSIWYG or markdown editor.
- **Mobile Responsiveness:** All themes and layouts must be clean/mobile optimized.
- **Settings/Privacy:** Option to hide personal info, select which sections and links are shown.

## Features You SHOULD NOT Include

- **Advanced blogging/content management:** Not a full CMS, avoid adding unrelated page types.
- **Multi-user dashboards/admin roles:** Keep it a personal generator, not SaaS; no user database/authentication unless explicitly needed.
- **E-commerce/cart integration:** Not for selling products or digital downloads.
- **Complex social media backends:** Social icons/links only; no feed, login, or network building.
- **Heavy analytics/advertising:** Avoid complex tracking, overlays, ad integrations.

## Useful Flowcharts

```
[Start]
   |
[Upload Resume] --> [Parse Resume] --> [Map Data to Website]
   |                                    |
[Select Template] <---------------------|
   |
[Edit/Customize Fields]
   |
[Preview Generated Site]
   |
[Export/Deploy]
   |
[Done]
```

## Recommended Folder Structure (Next.js example)[1][2]

```
portfolio-generator/
└── public/              # Static assets (images, fonts)
└── src/
    ├── components/      # Reusable UI components (ProjectCard, ProfileHeader, ThemeSelector)
    ├── layouts/         # Navbar, Footer, Theme/Layout wrappers
    ├── pages/           # /index, /about, /projects, /contact
    ├── hooks/           # Custom React hooks (useResumeParse, useTheme)
    ├── styles/          # Tailwind config, global/styles.css
    ├── utils/           # Resume parsing, formatters
    ├── services/        # API calls, file upload logic
    ├── context/         # Global state/context (theme, resume data)
    ├── constants/       # Static data, themes definitions
    ├── config/          # Environment variables, site config
    ├── types/           # TypeScript interfaces (Resume, Project, etc.)
└── .env                 # Environment variables
└── next.config.js       # Next.js config
└── package.json         # Dependencies
└── README.md            # Docs
```

## Key Components To Design

- **ResumeUploader**: Upload field + validation (file/format).
- **ResumeParser**: Backend/API module for extracting structured data from the CV file.
- **PortfolioBuilder**: Maps parsed data to theme/layout; lets user edit sections.
- **ThemeSelector**: UI for previewing/changing templates.
- **PortfolioPreview**: Displays final site version (live update on edits).
- **ExportButton**: Triggers HTML/CSS export, deploy to Netlify/Vercel, or download ZIP.
- **SectionEditor**: Inline/Markdown editing for each website section.
- **SettingsPanel**: Privacy options, section toggling.
- **NavBar/Footer**: Shared layout components.

## Additional Tips
- Use clear navigation and simple UI - don’t overcomplicate the process or design.
- For resume parsing, call a dedicated parser API/backend function (can start local before cloud).
- Modularize themes and layouts so new templates can be added easily in the future.
- Keep settings minimal—site personalization, privacy toggles, and nothing more.