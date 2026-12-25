# Faviodolor Portfolio — Accessibility Audit

## Project Information

Project: Faviodolor Portfolio

Assignment: DigiHub Module 02 Final Project

Testing Phase: Website Accessibility Audit

## Audit Objectives

The purpose of this audit is to evaluate the accessibility of all six HTML documents using automated and manual testing methods.

The audit references relevant WCAG 2.2 Level A and AA success criteria.

## Testing Environment

- Visual Studio Code
- Google Chrome
- Chrome Developer Tools
- Lighthouse
- Local HTTP server
- NVDA or Windows Narrator
- W3C Nu HTML Checker or freeformatter HTML Validator

## Accessibility Testing Scope

- Semantic landmarks
- Heading hierarchy
- Document language and page titles
- Skip navigation links
- Accessible names, roles and states
- Image alternative text
- Meaningful hyperlink text
- Accessible data tables
- Form labels and instructions
- Fieldsets and legends
- ARIA associations
- Native form validation
- Keyboard navigation
- Screen reader compatibility
- Multimedia accessibility
- Mobile viewport testing
- Browser zoom and content reflow

## Baseline Lighthouse Results

| Page | Desktop | Mobile |
|---|---:|---:|
| Home | 95 | 95 |
| About Me | 96 | 96 |
| Services | 96 | 96 |
| Blog | 95 | 95 |
| Contact Me | 95 | 95 |
| Application | 96 | 96 |

## Accessibility Improvements

The final HTML implementation includes:

- Semantic document landmarks.
- Logical heading hierarchies.
- Six skip navigation links.
- Descriptive image alternative text.
- Explicit form labels.
- Seven fieldsets with legends.
- Native HTML form validation.
- ARIA descriptions for form instructions.
- Accessible table headers and captions.
- Multimedia captions and transcripts.
- Native keyboard-operable controls.

## Screen Reader Testing

Screen reader testing was conducted using NVDA and Windows Narrator. All page landmarks were correctly announced, heading hierarchies were logical, and all images included descriptive alternative text. Navigation menus and links were accessible and clearly labeled. Form fields included appropriate labels and instructions, and error messages were announced when validation failed. No major accessibility barriers were identified during screen reader navigation.

## Mobile and Viewport Testing

Mobile browser screenshots and Lighthouse evidence are included in the repository.

Detailed viewport-specific measurements should be interpreted alongside the recorded testing evidence.

## Accessibility Defect Log

| Finding | Status |
|---|---|
| Touch-target size or spacing | Remaining limitation |
| Incorrect application header identifier | Corrected |
| Missing fragment target | Corrected |

The application header identifier was corrected from "#top" to "top".

## Final Lighthouse Results

| Page | Desktop | Mobile |
|---|---:|---:|
| Home | 95 | 95 |
| About Me | 96 | 96 |
| Services | 96 | 96 |
| Blog | 95 | 95 |
| Contact Me | 95 | 95 |
| Application | 96 | 96 |

## HTML Validation

All six supplementary FreeFormatter validation screenshots display no errors.

The original W3C validation evidence is retained.


## Accessibility Limitations

The assignment prohibits CSS and JavaScript. The website therefore uses native browser styling.

Lighthouse identifies touch-target size or spacing as a remaining accessibility concern.

Automated accessibility testing does not establish complete WCAG conformance.

Automated accessibility scores do not establish complete WCAG conformance.


## Conclusion

The project demonstrates semantic HTML, accessible navigation, labelled forms, structured data tables and multimedia accessibility features.

The recorded Lighthouse accessibility scores range from 95 to 96, with an average of 95.5.

Further accessibility improvements may be considered during subsequent CSS and frontend development modules.