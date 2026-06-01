# BackstopJS Visual Regression Testing Framework

## Overview

This project uses BackstopJS for visual regression testing. BackstopJS captures screenshots of web pages and compares them against baseline (reference) images to detect unintended UI changes.

Visual regression testing helps ensure that changes to the application do not introduce unexpected visual differences.

---

# Prerequisites

Before using BackstopJS, install the following:

## Node.js

Download and install Node.js:

https://nodejs.org/

Verify installation:

```bash
node -v
npm -v
```

---

# Installation

Install BackstopJS as a project dependency:

```bash
npm install --save-dev backstopjs
```

Verify installation:

```bash
npx backstop --version
```

---

# Initial Setup

Initialize BackstopJS:

```bash
npx backstop init
```

This creates the following structure:

```text
backstop.json
backstop_data/
├── bitmaps_reference/
├── bitmaps_test/
├── html_report/
└── ci_report/
```

---

# How BackstopJS Works

BackstopJS follows a simple workflow:

1. Open the target webpage.
2. Capture screenshots.
3. Save screenshots as reference images.
4. Capture new screenshots during test execution.
5. Compare new screenshots with reference images.
6. Generate a visual report showing differences.

Workflow:

```text
Reference Image
       ↓
Current Screenshot
       ↓
Image Comparison
       ↓
Visual Report
```

---

# Configuration

Main configuration file:

```text
backstop.json
```
---

# Important Configuration Sections

## Viewports

Defines browser screen sizes.

Example:

```json
"viewports": [
  {
    "label": "desktop",
    "width": 1366,
    "height": 768
  },
  {
    "label": "mobile",
    "width": 375,
    "height": 812
  }
]
```

---

## Scenarios

Defines pages to test.

Example:

```json
"scenarios": [
  {
    "label": "Login Page",
    "url": "https://example.com/login"
  }
]
```

---

# Running Tests

## Generate Reference Images

Reference images must be created before running comparisons.

```bash
npx backstop reference
```

Generated images are stored in:

```text
backstop_data/bitmaps_reference/
```

---

## Execute Visual Regression Tests

Run comparison tests:

```bash
npx backstop test
```

BackstopJS will:

* Capture current screenshots
* Compare with references
* Generate test reports

---

## Approve New Changes

If visual changes are expected and correct:

```bash
npx backstop approve
```

This replaces reference images with the latest screenshots.

---

# Reports

After execution, reports are generated in:

```text
backstop_data/html_report/
```

Open report manually:

### Windows

```bash
start backstop_data\html_report\index.html
```

### Mac

```bash
open backstop_data/html_report/index.html
```

### Linux

```bash
xdg-open backstop_data/html_report/index.html
```

The report displays:

* Reference image
* Test image
* Difference image
* Mismatch percentage

---

# Common Commands

## Initialize Project

```bash
npx backstop init
```

## Create Baseline Images

```bash
npx backstop reference
```

## Run Visual Tests

```bash
npx backstop test
```

## Approve New Baseline

```bash
npx backstop approve
```

## Run with Detailed Logs

```bash
npx backstop test --verbose
```

---

# How to Modify Existing Tests

## Add a New Page

Update the `scenarios` section:

```json
{
  "label": "Dashboard",
  "url": "https://example.com/dashboard"
}
```

Example:

```json
"scenarios": [
  {
    "label": "Login",
    "url": "https://example.com/login"
  },
  {
    "label": "Dashboard",
    "url": "https://example.com/dashboard"
  }
]
```

After modifying:

```bash
npx backstop reference
```

---

## Add a New Viewport

```json
{
  "label": "tablet",
  "width": 768,
  "height": 1024
}
```

Example:

```json
"viewports": [
  {
    "label": "desktop",
    "width": 1366,
    "height": 768
  },
  {
    "label": "tablet",
    "width": 768,
    "height": 1024
  }
]
```

Then regenerate references:

```bash
npx backstop reference
```

---

## Update Existing Baseline Images

When UI changes are intentional:

```bash
npx backstop approve
```

or

```bash
npx backstop reference
```

---

# Troubleshooting

## Report Not Updating

Delete generated files and rerun:

```bash
rmdir /s /q backstop_data\html_report
rmdir /s /q backstop_data\bitmaps_test

npx backstop test
```

---

# Project Structure

```text
project-root/
├── backstop.json
├── backstop_data/
│   ├── bitmaps_reference/
│   ├── bitmaps_test/
│   ├── html_report/
│   └── ci_report/
├── package.json
└── node_modules/
```
