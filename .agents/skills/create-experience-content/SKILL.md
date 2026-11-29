---
name: create-experience-content
description: Assists in creating or formatting professional work experience entries in the portfolio's LinkedIn-style experience section with strict validation.
---

# Create Experience Content Skill

This skill assists in formatting, validating, and generating professional work experience posts for the portfolio website at `mysite/content/experience/<slug>/index.md`.

## Experience Section Overview

The Experience section renders a LinkedIn-styled interactive timeline card with company logos, role badges, duration metadata, location tags, and role descriptions. When multiple sequential roles are held at the same company, the layout automatically renders a connected vertical sub-role timeline.

- **Content Path:** `mysite/content/experience/<slug>/index.md`
- **Logo Assets Path:** `mysite/assets/images/company logo/<logo_image_filename>`
- **Ordering:** Handled by `weight` (lower weight = appears first at the top, typically starting with 1 for the most recent role).

---

## Frontmatter & Content Specification

### Hugo Frontmatter (YAML)
```yaml
---
title: "<Role> @ <Company>"
date: YYYY-MM-DD
draft: false
description: "<1-2 sentence summary of core scope, tech domain, and business impact.>"
tags: ["<role-keyword>", "<company-slug>", "<tech-1>", "<tech-2>", "<cloud/platform>"]
weight: <integer, e.g. 1 for current role, 2 for previous>
company: "<Official Company Name, e.g. Tiket.com>"
role: "<Official Job Title, e.g. Senior Software Engineer>"
employment_type: "<Full-time | Part-time | Internship | Contract | Freelance>"
start_date: "<Mon YYYY, e.g. Feb 2026>"
end_date: "<Mon YYYY | Present>"
location: "<City, State, Country, e.g. Bengaluru, Karnataka, India>"
work_type: "<On-site | Hybrid | Remote>"
logo_initials: "<2-4 capital letters, e.g. TK>"
logo_color: "<Hex color code, e.g. #0064d2>"
logo_image: "<filename_in_company_logo_folder.png>"  # e.g., tiket_logo.png
---
```

---

### Standard Content Structure
```markdown
# Role Overview

As a <Role> at **<Company>**, <narrative describing core focus areas, scale of applications, architecture ownership, and key stakeholder interactions>.

# Key Responsibilities

- **<Domain Area 1>**: <Description of technical duties and delivery>.
- **<Domain Area 2>**: <Description of architecture, code quality, or performance initiatives>.
- **<Domain Area 3>**: <Description of cross-functional collaboration, mentorship, or processes>.

# Technologies Used

- **Mobile / Frontend**: <e.g., Kotlin, Jetpack Compose, Coroutines, Flow>
- **Backend / Microservices**: <e.g., Java Spring Boot, REST APIs, Kafka>
- **Cloud & DevOps**: <e.g., AWS, Docker, Kubernetes, CI/CD pipelines>
- **Engineering Practices**: <e.g., Agile, System Design, Unit/Integration Testing>

# Key Achievements & Impact

- <Quantifiable impact 1, e.g., Reduced app crash rate, optimized latency, scaled user workflows>.
- <Quantifiable impact 2, e.g., Mentored junior engineers, led architectural migration>.
```

---

## Input Validation & Questioning Checklist

Before creating the file, the agent **MUST** check for missing fields or contextual inconsistencies. If any information is missing or deviated, **ask the user clarifying questions before proceeding**:

### 1. Mandatory Fields Validation (Ask if missing)
- **Company Name (`company`)**: Official organization name.
- **Job Title (`role`)**: Exact designation.
- **Employment Type (`employment_type`)**: Must be specified (`Full-time`, `Part-time`, `Internship`, `Contract`, `Freelance`).
- **Date Range (`start_date`, `end_date`)**: Start month & year; end month & year (or `"Present"` if currently working there).
- **Location & Work Mode**: Work location (city, country) and mode (`On-site`, `Hybrid`, `Remote`).
- **Logo Configuration**: 
  - Logo file in `mysite/assets/images/company logo/`
  - Fallback initials (`logo_initials`) and brand color hex code (`logo_color`).

### 2. Context Deviation & Anomaly Detection (Ask to clarify)
- **Hobby / Side Project Deviation**: If the user submits a GitHub project or side app with no corporate employment, ask: *"Is this a formal employment/client engagement, or would you like to add this to the **Projects** section instead?"*
- **College Degree Deviation**: If the submission is a degree, thesis, or university program, redirect to the **Education** section.
- **Community Volunteering Deviation**: If the role is community leadership (e.g., Meetup co-organizer, speaker) without corporate employment, recommend adding to the **Community** section.
- **Date Chronology Check**: Ensure `end_date` is not chronologically earlier than `start_date`.
- **Weight Ordering**: Verify existing weights in `mysite/content/experience/` so that the newest active role gets the lowest weight (`weight: 1` or next in order).

---

## Step-by-Step Procedure

1. **Input Verification**: Check required parameters against the checklist. Prompt the user for missing or ambiguous details.
2. **Slug Generation**: Use kebab-case e.g. `<company-slug>-<role-slug>` (e.g. `tiket-senior-software-engineer`).
3. **Determine Path**: `mysite/content/experience/<slug>/index.md`.
4. **Draft and Create File**: Populate the frontmatter and markdown sections.
5. **Logo Asset Placement**: Prompt the user to place the company logo into `mysite/assets/images/company logo/<logo_image>`.
