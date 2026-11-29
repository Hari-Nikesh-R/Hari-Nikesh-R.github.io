---
name: create-scuba-content
description: Assists in creating or formatting scuba diving certification credentials and dive expedition log posts in the portfolio's scuba section with strict validation.
---

# Create Scuba Content Skill

This skill assists in formatting, validating, and generating scuba diving certification credentials and expedition dive logs for the portfolio website at `mysite/content/scuba/<slug>/index.md`.

## Scuba Section Overview

The Scuba section documents underwater credentials, dive logs, marine life discoveries, and personal reflections on disciplined underwater execution. The section supports two distinct post formats:
1. **Certification / Credential Post** (Official diving qualification e.g., PADI Open Water, Advanced Open Water, Rescue Diver, Nitrox).
2. **Dive Expedition / Log Post** (Specific dive trip or site exploration e.g., Havelock Island Night Dive, Lakshadweep Atoll Exploration).

- **Content Path:** `mysite/content/scuba/<slug>/index.md`
- **Image Assets Path:** `mysite/assets/images/<folder_name>/` or `mysite/static/images/<folder_name>/`
- **Image References in Markdown/Frontmatter:** `images/<folder_name>/<image_name>.png`

---

## Frontmatter & Content Specification

### Hugo Frontmatter (YAML)
```yaml
---
title: "<Certification or Dive Title, e.g. PADI Advanced Open Water Diver>"
date: YYYY-MM-DD
draft: false
description: "<Brief 1-2 sentence description including qualification, agency, and dive location.>"
tags: ["scuba", "padi", "<level/specialty>", "<location>", "adventure"]
featureimage: "images/<folder_name>/<feature_image_name>.png"
---
```

---

### Option A: Certification / Credential Post Format

```markdown
# Certification Overview

I am a certified **<Agency + Level, e.g. PADI Advanced Open Water Diver>**, holding the qualification for **<Standard, e.g. ISO 24801-2: Diver Level 2 (Autonomous Diver)>**. <Narrative describing training journey and core achievement>.

![<Certification Card / Moment>](images/<folder_name>/<feature_image_name>.png)

# Credential Details

- **PADI / Agency Number**: <Credential ID, e.g. 2603AM4562>
- **Certification Date**: <Month DD, YYYY>
- **Training Center**: [<Center Name>](<Center URL>) (<Island / City, Region, Country>)
- **Instructor**: <Instructor Name> (<Agency / PADI ID>)
- **Qualification Level**: <e.g., ISO 24801-2 (Autonomous Diver) / Adventure Diver>

# Training Details

- Completed **<Number> Adventure Dives / Training Dives** as part of the certification process.
- **Deep Dive**: Reached depths of **<Max Depth, e.g. 30+ meters (~100 feet)>**, operating under high hydrostatic pressure.
- **Underwater Navigation**: Executed compass navigation and natural landmark navigation.
- **Buoyancy & Trim**: <Details on peak performance buoyancy and neutral trim control>.

![<Underwater Skill / Dive Photo>](images/<folder_name>/<image_name_2>.png)

# Skills Acquired

- Ability to operate calmly and effectively in high-pressure and low-visibility environments.
- Strong situational awareness, continuous buddy communication, and risk mitigation.
- Precision air consumption and meticulous gas resource management.
- Emergency problem-solving, equipment handling, and simulated failure recovery.

# The <Location> Experience

Training at sites such as *<Site 1>* and *<Site 2>* in <Region> provided direct exposure to:
- Marine life: <e.g., reef sharks, manta rays, hawksbill turtles, moray eels, pristine coral reefs>.
- Environmental dynamics: <e.g., thermoclines, drift currents, open ocean surge>.

![<Marine Life / Landscape Photo>](images/<folder_name>/<image_name_3>.png)

# Professional Relevance

Scuba diving at advanced levels mirrors complex software engineering:
- **Composure Under Pressure**: Handling high-stakes, real-time anomalies methodically.
- **Execution Discipline**: Strict adherence to critical protocols without deviation.
- **Constrained Environments**: Making sound decisions under resource and visibility constraints.
```

---

### Option B: Dive Expedition / Log Post Format

```markdown
# Expedition Overview

<Narrative summary of the dive expedition, location, dive purpose, and overall ocean conditions.>

![<Expedition Hero Image>](images/<folder_name>/<feature_image_name>.png)

# Dive Parameters

- **Dive Site**: <Site Name, e.g., Dixon's Pinnacle / Johnny's Gorge>
- **Location**: <Location, e.g., Havelock Island, Andaman & Nicobar, India>
- **Date & Dive Number**: <Date> · Dive #<Number>
- **Max Depth**: <e.g., 28 meters / 92 feet>
- **Bottom Time**: <e.g., 42 minutes>
- **Water Temperature**: <e.g., 28°C / 82°F>
- **Visibility**: <e.g., 25+ meters>
- **Dive Type**: <Drift Dive | Deep Reef | Night Dive | Wreck Exploration>

# Marine Life & Observations

- <Observation 1, e.g., School of barracudas and trevallies hunting at the drop-off>.
- <Observation 2, e.g., Vibrant soft coral fans along the current wall>.
- <Observation 3, e.g., Green sea turtle resting on the coral plateau>.

![<Underwater Photo>](images/<folder_name>/<image_name_2>.png)

# Key Takeaways & Reflections

<Reflections on navigation, current management, environmental awareness, and personal growth>.
```

---

## Input Validation & Questioning Checklist

Before generating the file, the agent **MUST** review the input parameters. If any essential information is missing or inconsistent, **stop and ask the user clarifying questions**:

### 1. Mandatory Data Checks (Ask if missing)
- **Post Type**: Clarify whether this is a **Certification Credential** or an **Expedition Dive Log**.
- **For Certification**:
  - Agency (e.g. PADI, SSI) and Certification Title
  - Credential ID / PADI Number
  - Certification Date (must not be in the future)
  - Dive Center name & location
  - Instructor name and credentials
  - Max depth reached and key skills mastered
- **For Dive Log**:
  - Dive site name and geographical region
  - Depth, bottom time, and date
  - Marine life observed
- **Images**: Folder name and image files in `mysite/assets/images/<folder_name>/`.

### 2. Context Deviation & Anomaly Detection (Ask to clarify)
- **Non-Diving Adventure**: If the user submits outdoor activities unrelated to scuba diving (e.g. trekking, marathon, paragliding), point out that the `mysite/content/scuba/` section is specifically dedicated to scuba diving, and ask whether they would prefer to create a separate general section or keep it restricted to diving.
- **Date Check**: Ensure the date is valid (YYYY-MM-DD) and not in the future relative to UTC.
- **Link & References in Index**: Remind the user to add the new post to the featured list in `mysite/content/scuba/_index.md` if desired.

---

## Step-by-Step Procedure

1. **Clarify & Validate**: Verify post type (certification vs log), extract all required parameters, and ask clarifying questions if anything is missing.
2. **Slug Generation**: Create a lowercase kebab-case slug (e.g. `padi-rescue-diver`, `havelock-night-dive`).
3. **Determine Path**: `mysite/content/scuba/<slug>/index.md`.
4. **Draft and Create File**: Construct frontmatter and formatted markdown sections.
5. **Asset Instructions**: Prompt user to place image assets into `mysite/assets/images/<folder_name>/`.
