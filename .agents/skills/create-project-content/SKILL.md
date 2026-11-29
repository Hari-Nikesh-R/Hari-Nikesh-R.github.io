---
name: create-project-content
description: Assists in creating or formatting new project showcase entries in the portfolio's projects section with interactive filters and strict validation.
---

# Create Project Content Skill

This skill assists in formatting, validating, and generating project showcase posts for the portfolio website at `mysite/content/projects/<slug>/index.md`.

## Projects Section Overview

The Projects page features an interactive category filter bar (`All Projects`, `🤖 AI & Machine Learning`, `📱 Android & Mobile`, `☁️ Backend & Cloud`, `🛠️ Developer Tools`) and responsive project cards. Every project entry must declare proper category tags and metadata to ensure correct sorting and display.

- **Content Path:** `mysite/content/projects/<slug>/index.md`
- **Image Assets Path:** `mysite/assets/images/<slug>/` or `mysite/static/images/<slug>/`
- **Image Reference in Frontmatter/Markdown:** `images/<slug>/<feature_image_name>.png`

---

## Frontmatter & Content Specification

### Hugo Frontmatter (YAML)
```yaml
---
title: "<Project Name>"
date: YYYY-MM-DD
draft: false
description: "<1-2 sentence description explaining what the project does and its core value proposition.>"
summary: "<Brief single-line summary used on list cards.>"
weight: <integer, e.g. 10>
tags: ["projects", "<domain>", "<tech-1>", "<tech-2>"]
projectCategories: ["<category>"]  # Allowed: "ai", "mobile", "backend", "tools"
isAiProject: <true | false>        # Set to true if project belongs to AI / Machine Learning
featureimage: "images/<slug>/<feature_image_name>.png"  # Optional card preview image
---
```

### Valid Project Categories
The project filter on the website strictly recognizes these categories:
- `ai`: 🤖 AI & Machine Learning (Agents, LLMs, Computer Vision, On-device AI, Vector DBs)
- `mobile`: 📱 Android & Mobile (Kotlin, Jetpack Compose, Flutter, Android SDK)
- `backend`: ☁️ Backend & Cloud (Java, Spring Boot, Microservices, AWS, Kafka, Databases)
- `tools`: 🛠️ Developer Tools & Utilities (CLI utilities, Python scripts, open-source packages, libraries)

*Note: A project may specify multiple categories if applicable (e.g. `["ai", "mobile"]` for on-device AI apps).*

---

### Standard Content Structure
```markdown
## Overview

<Clear explanation of the problem the project solves, target users, and key architectural highlights.>

## Key Features

- **<Feature 1>**: <Description>
- **<Feature 2>**: <Description>
- **<Feature 3>**: <Description>

## Skills / stack

- **Languages & Frameworks**: <e.g., Kotlin, Java, Spring Boot, Python>
- **Cloud & Infrastructure**: <e.g., AWS, Docker, Jenkins>
- **Libraries / Tools**: <e.g., Room, Coroutines, LangChain, SonarQube>

## Links

- **GitHub Repository**: [<repo-name>](https://github.com/<owner>/<repo>)
- **Live Demo / Store**: [<Product Name>](<URL>)
- **Article / Documentation**: [Read Writeup](<URL>)
```

---

## Input Validation & Questioning Checklist

Before generating the file, the agent **MUST** validate all supplied inputs against the checklist below. If any required information is missing or deviates from expectations, **stop and ask the user clarifying questions**:

### 1. Mandatory Data Checks (Ask if missing)
- **Project Name (`title`)**: Must be a clear product/tool title.
- **Project Categories (`projectCategories`)**: Must identify at least one of `ai`, `mobile`, `backend`, or `tools`. If not provided, inspect the tech stack and ask the user to confirm the desired filter category.
- **Summary & Description**: Need a brief summary for the project card and a 1-2 sentence meta description.
- **Tech Stack (`skills / stack`)**: List of core technologies, frameworks, and tools used.
- **Links**: Ask if there is a GitHub repository, live app/demo link, or documentation link available.

### 2. Context Deviation & Anomaly Detection (Ask to clarify)
- **Role / Employment Deviation**: If the user submits full-time employment details (e.g., "Senior Software Engineer at Tiket.com"), warn them that this belongs to the **Experience** section (`mysite/content/experience/`), and ask whether they want to create an Experience entry or a specific Project built during that tenure.
- **Academic Degree Deviation**: If the submission is an educational qualification (e.g. M.Tech, B.E.), redirect them to the **Education** section.
- **Event / Talk / Award Deviation**: If the content is a talk, workshop, or award, ask if they intended to add it to **Community** or **Honors**.
- **Date Check**: Ensure the date is valid (YYYY-MM-DD) and not set in the future.
- **Weight Assignment**: Inspect existing projects in `mysite/content/projects/` to assign an appropriate weight if ordering is desired.

---

## Step-by-Step Procedure

1. **Information Gathering & Validation**:
   - Extract title, categories, summary, tech stack, and links.
   - If anything is missing or ambiguous, ask the user clarifying questions.
2. **Slug Generation**:
   - Convert title to kebab-case (e.g. `blikli-retail-app`, `csv-excel-matcher`).
3. **Determine Path**:
   - Target file: `mysite/content/projects/<slug>/index.md`.
4. **Draft & Write**:
   - Write standard Hugo markdown frontmatter and content sections.
5. **Asset Instructions**:
   - If images or banners are referenced, inform the user to place them in `mysite/assets/images/<slug>/`.
