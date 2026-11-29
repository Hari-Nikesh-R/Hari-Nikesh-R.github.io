---
name: create-community-content
description: Assists in creating or formatting new community content posts in the portfolio's community section with strict validation and questioning.
---

# Create Community Content Skill

This skill assists in formatting, validating, and generating community event posts for the portfolio website at `mysite/content/community/<slug>/index.md`.

## Community Section Overview

The Community section documents conference talks, meetups, guest lectures, hackathon juries, and student mentorship sessions. Every entry tracks the contributor role (`speaker`, `organizer`, `attendee`), event metadata, and reflections.

- **Content Path:** `mysite/content/community/<slug>/index.md`
- **Image Assets Path:** `mysite/assets/images/<slug>/` or `mysite/static/images/<slug>/`
- **Image References in Markdown/Frontmatter:** `images/<slug>/<feature_image_name>.png`

---

## Formatting Requirements

Every community event post must follow this exact markdown structure:

### 1. Hugo Frontmatter (YAML)
```yaml
---
title: "<Title of the Event, e.g. Guest Speaker @ SECE 2026>"
date: YYYY-MM-DD
draft: false
featureimage: "images/<slug>/<feature_image_name>.png"
description: "<Brief 1-2 sentence description of the session, host, and topic>"
tags: ["community", "<event-tag>", "<tech-tag>"]
aliases: ["/talks/<slug>/"]
communityRoles: [<roles: "speaker" | "organizer" | "attendee">]
---
```

### 2. Event Summary Section
```markdown
# Event Summary

<Event overview: background of the hosting community/college, event objectives, topic covered, and audience engagement.>
```

### 3. My Contribution / Learnings Section
```markdown
# My Contribution / Learnings

<Narrative explaining specific contributions made (talk delivered, panel moderation, mentorship provided) and key takeaways/learnings.>
```

---

## Input Validation & Questioning Checklist

Before creating the file, the agent **MUST** validate all supplied inputs against the checklist below. If any required information is missing or deviates from expectations, **stop and ask the user clarifying questions**:

### 1. Mandatory Data Checks (Ask if missing)
- **Title**: Clear title including the event/session name and institution/community.
- **Roles (`communityRoles`)**: Must be one or more of `speaker`, `organizer`, `attendee`. If not specified, ask the user to clarify their role.
- **Date**: YYYY-MM-DD format (must not be in the future relative to UTC).
- **Event Summary**: Summary of what the event was about.
- **My Contribution / Learnings**: Specific duties performed, key takeaways, and reflections.
- **Images**: Inquire if there are photos or presentation slides to place in `mysite/assets/images/<slug>/`.

### 2. Context Deviation & Anomaly Detection (Ask to clarify)
- **Award / Recognition Deviation**: If the user submits an honor or award received (e.g. "Best Alumni Award" or "Youngest Speaker Award"), ask: *"This appears to be an award or accolade. Would you prefer adding this to the **Honors** section (`mysite/content/honors/`) or as a community talk?"*
- **Corporate Job Deviation**: If the submission is regular full-time job work, redirect to the **Experience** section.
- **Product / Code Project Deviation**: If the submission is a standalone software product or library without an event/community gathering, redirect to **Projects**.
- **Role Verification**: Reject any role value outside of `speaker`, `organizer`, `attendee` and prompt the user to choose the most fitting one.

---

## Step-by-Step Procedure

1. **Extract & Validate Info**: Check all parameters against the checklist. Ask clarifying questions for any missing or ambiguous data.
2. **Generate Slug**: Create a URL-friendly lowercase kebab-case slug based on the title (e.g. `guest-speaker-sece-2026`, `bangalore-jug-meetup-oracle-2026`).
3. **Determine Filepath**: Save to `mysite/content/community/<slug>/index.md`.
4. **Draft Content**: Construct frontmatter and the two required sections (`# Event Summary` and `# My Contribution / Learnings`).
5. **Write File & Asset Guidance**: Write the file and instruct user to place photos into `mysite/assets/images/<slug>/`.
