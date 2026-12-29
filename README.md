# Accessibility Baseline & Repository Architecture Audit

A small demonstration project showing a basic accessibility baseline, repository structure, and review checklist.

> **Important:** This is a sample/demo audit. It is not an audit of a real production repository or a certification of WCAG conformance. Update the project details and run the checks against your actual project before submitting it as your own work.

## Project goals
- Demonstrate semantic HTML and accessible form controls.
- Document a simple repository architecture.
- Provide a repeatable accessibility review checklist.
- Record known limitations and recommended next steps.

## Repository structure
```text
accessibility-baseline-repository-audit/
├── README.md
├── docs/
│   └── accessibility-audit.md
└── src/
    └── accessible-example.html
```

## Quick review
1. Open `src/accessible-example.html` in a browser.
2. Navigate using only the keyboard (Tab, Shift+Tab, Enter, Space).
3. Check that the form fields have visible labels.
4. Review `docs/accessibility-audit.md` and adapt the checklist to your actual repository.

## Baseline practices demonstrated
- Semantic landmarks (`header`, `main`, `footer`).
- One clear page heading and descriptive section headings.
- Explicit labels for form controls.
- Visible keyboard focus.
- Skip link to main content.
- Text and controls that do not rely on colour alone.

## Suggested validation
Use keyboard-only testing and a browser accessibility inspection tool. Automated tools can find some issues, but they do not replace manual testing with keyboard and assistive technology.
