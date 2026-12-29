# Accessibility Baseline Audit

## 1. Scope
This sample review covers the demonstration page in `src/accessible-example.html` and the repository documentation. It does not cover a production deployment, backend, mobile application, or every WCAG success criterion.

## 2. Repository architecture review
| Area | Baseline observation | Recommendation |
|---|---|---|
| Documentation | README explains purpose and structure | Keep setup and contribution instructions current |
| Source organization | Example page is separated under `src/` | Group future components by feature when the project grows |
| Audit evidence | This report records checks and limitations | Add screenshots, tool reports, and issue links from the real project |
| Maintainability | File names are descriptive | Add tests and a clear change/review process |

## 3. Accessibility checklist
| Check | Demonstrated / status | Manual follow-up |
|---|---|---|
| Semantic page landmarks | Demonstrated | Confirm landmarks are logical on every page |
| Heading hierarchy | Demonstrated | Check heading order on all pages |
| Form labels | Demonstrated | Confirm every control has an accessible name |
| Keyboard navigation | Focus styling included | Test every interactive element with keyboard |
| Skip navigation | Included | Confirm it moves focus/content to main area as expected |
| Colour contrast | Not measured in this sample | Measure text and control contrast with a contrast checker |
| Screen reader behaviour | Not tested | Test with a screen reader such as NVDA or TalkBack |
| Images and alternatives | No informative images used | Add meaningful alt text to informative images; use empty alt for decorative images |

## 4. Findings and next steps
1. Keep semantic HTML and explicit form labels.
2. Run keyboard-only checks on all interactive flows.
3. Measure colour contrast rather than relying on visual judgement.
4. Test with at least one screen reader.
5. Record each issue with steps to reproduce, expected result, actual result, and severity.
6. Re-run checks after fixes and attach genuine evidence.

## 5. Limitations
This is a learning/demo baseline, not a formal WCAG conformance audit. No automated scan, screen-reader test, contrast measurement, or production repository inspection has been performed for this sample.
