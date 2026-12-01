---
title: "mac-storage-cleaner"
date: 2026-12-01
draft: false
description: "A lightweight macOS storage analyzer and cleanup utility built entirely with Bash and native macOS utilities to help developers inspect and reclaim disk space transparently."
summary: "Lightweight Bash-based macOS storage analyzer and safe cleanup utility for developers."
weight: 1
tags: ["projects", "developer-tools", "bash", "macos", "cli", "open-source"]
projectCategories: ["tools"]
isAiProject: false
featureimage: "images/mac-storage-cleaner/mac-storage-cleaner-0.jpg"
---

![mac-storage-cleaner Banner](images/mac-storage-cleaner/mac-storage-cleaner-0.jpg)

## Overview

Developer machines accumulate storage over time. Android SDKs, Xcode DerivedData, Gradle caches, Docker images, npm dependencies, Flutter artifacts, and application leftovers can quietly consume significant amounts of disk space.

**mac-storage-cleaner** is a lightweight macOS storage analyzer and cleanup utility designed specifically for developers. Built entirely with Bash and native macOS utilities, it helps developers understand where their storage is going and reclaim disk space without relying on heavyweight applications, external dependencies, or AI-powered automation.

The primary design principle is simple: **make storage cleanup transparent, predictable, and completely controlled by the developer.**

![macOS Storage & Development Cache Analyzer Output](images/mac-storage-cleaner/mac-storage-cleaner-1.jpg)

## Key Features

- **Storage Analysis**: Identify large directories, development caches, hidden storage consumers, and unnecessary files occupying disk space.
- **Safe Cleanup (`--safe`)**: Remove disposable development caches and temporary files without touching essential project data.
- **Deep Cleanup (`--deep`)**: Perform advanced cleanup operations involving Android NDK versions, emulator data, APFS snapshots, Docker storage, and application leftovers.
- **Stale Dependency Detection (`--stale-deps`)**: Discover outdated `node_modules`, `.venv`, `target`, and `.dart_tool` directories with interactive deletion confirmation.
- **Dry Run (`--dry-run`)**: Preview cleanup operations before execution, allowing developers to inspect the impact before making changes.

## Engineering Philosophy

This project deliberately avoids unnecessary complexity:

- No AI agents.
- No API calls.
- No external dependencies.

Instead, it uses Bash and native UNIX utilities to perform predictable operations with transparent execution. The goal is not to automate everything blindly, but to give developers visibility and control over their own machines.

## Skills / Stack

- **Languages & Frameworks**: Bash, Shell Scripting
- **Operating System**: macOS
- **System Utilities**: Native macOS tools, UNIX command-line utilities
- **Development Ecosystem**: Android SDK, Docker CLI
- **Engineering Concepts**: Storage Analysis, Filesystem Management, Safe Cleanup, CLI Automation

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Hari-Nikesh-R/mac-storage-cleaner.git
cd mac-storage-cleaner
chmod +x scripts/*.sh
```

Analyze storage:

```bash
./scripts/analyze.sh
```

Preview deep cleanup:

```bash
./scripts/cleanup.sh --deep --dry-run
```

Run safe cleanup:

```bash
./scripts/cleanup.sh --safe
```

## Links

- **GitHub Repository**: [mac-storage-cleaner](https://github.com/Hari-Nikesh-R/mac-storage-cleaner)
- **Blog / Writeup**: [I Almost Built an AI Agent to Delete Cache Files — Then I Came to My Senses (Medium)](https://medium.com/@hari.nikesh.r.cce/i-almost-built-an-ai-agent-to-delete-cache-files-then-i-came-to-my-senses-92688b57ec70)
- **License**: MIT License
