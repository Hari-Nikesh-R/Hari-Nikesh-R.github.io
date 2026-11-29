---
name: create-education-content
description: Assists in creating or formatting academic degrees and educational institution entries in the portfolio's education section with strict validation.
---

# Create Education Content Skill

This skill assists in formatting, validating, and generating academic degree and institution posts for the portfolio website at `mysite/content/education/<slug>/index.md`.

## Education Section Overview

The Education section renders an institution timeline card with university/college branding logos, degree titles, duration, academic specialization details, and external verification links.

- **Content Path:** `mysite/content/education/<slug>/index.md`
- **Logo Assets Path:** `mysite/assets/images/education_logo/<logo_image_filename>`
- **Ordering:** Controlled by `weight` (lower weight = higher priority / displayed at top).

---

## Frontmatter & Content Specification

### Hugo Frontmatter (YAML)
```yaml
---
title: "<Institution Full Name, e.g. Indian Institute of Information Technology, Dharwad>"
company: "<Institution Full Name>"
role: "<Degree and Branch, e.g. Master of Technology - MTech, Data Science and Artificial Intelligence>"
start_date: "<YYYY | Mon YYYY, e.g. 2025>"
end_date: "<YYYY | Mon YYYY | Present, e.g. 2027>"
location: "<City, State, Country, e.g. Dharwad, Karnataka, India>"
work_type: "<On-site | Hybrid | Online>"
logo_initials: "<Acronym / Initials, e.g. IIITDWD>"
logo_color: "<Hex color, e.g. #1e3a8a>"
logo_image: "<filename_in_education_logo_folder.png>"
date: YYYY-MM-DD
draft: false
description: "<Brief 1-2 sentence description of the academic program and focus.>"
tags: ["education", "<institution-slug>", "<degree-code>", "<specialization>"]
weight: <integer, e.g. 1 for ongoing/highest degree, 2 for previous>
---
```

---

### Standard Content Structure
```markdown
# Program Overview

<Overview of the degree, institution reputation, academic rigor, and research or technical grounding.>

# Academic Performance & Details

- **Degree**: <Full Degree Title>
- **Specialization**: <Domain / Department>
- **CGPA / Grade**: <e.g., 8.9 / 10.0 or First Class with Distinction (if available)>
- **Key Coursework**: <List of core subjects, e.g., Statistical Machine Learning, Deep Learning, Natural Language Processing, Distributed Systems, Advanced Data Structures>

# Research / Academic Initiatives

- <Research areas, thesis topics, lab projects, or conference participations>.

---

# Relevant Links

- **Institution Website:** [<Institution Name>](<Institution URL>)
- **LinkedIn / Convocation Post:** [View Post](<URL>)
```

---

## Input Validation & Questioning Checklist

Before writing the file, the agent **MUST** ensure all necessary information is present and consistent. If anything is missing or deviated, **ask the user clarifying questions before proceeding**:

### 1. Mandatory Data Verification (Ask if missing)
- **Institution Name (`title`, `company`)**: Full official name of college or university.
- **Degree & Major (`role`)**: Exact degree specification (e.g., B.E., B.Tech, M.Tech, M.S.) and discipline.
- **Duration (`start_date`, `end_date`)**: Start year and expected/completed graduation year.
- **Location & Mode**: Campus location and attendance mode (`On-site`, `Hybrid`, `Online`).
- **Logo Configuration**: Logo filename in `mysite/assets/images/education_logo/` plus fallback initials and color.

### 2. Context Deviation & Anomaly Detection (Ask to clarify)
- **Non-Degree Certification Deviation**: If the user submits an online course certificate (e.g. Coursera, Udemy) or professional credential (e.g. AWS Certified, PADI Scuba):
  - If technical award/certification: Ask if they want to add it under **Honors** (`mysite/content/honors/`).
  - If scuba diving credential: Ask if they want to add it under **Scuba** (`mysite/content/scuba/`).
- **Job / Company Role Deviation**: If the user submits employment details, redirect them to the **Experience** section.
- **Academic Year Sanity Check**: Verify `end_date` is not before `start_date`. If ongoing, `end_date` can be set to the expected future year or `"Present"`.

---

## Step-by-Step Procedure

1. **Verify Requirements**: Check that all degree details are provided. Prompt the user for missing or ambiguous info.
2. **Generate Slug**: Use kebab-case for the college/institution abbreviation (e.g. `iiit-dharwad`, `sece`).
3. **Determine Path**: `mysite/content/education/<slug>/index.md`.
4. **Draft and Write File**: Generate frontmatter and body adhering to the template.
5. **Logo Asset Placement**: Prompt the user to place the logo inside `mysite/assets/images/education_logo/<logo_image>`.
