## Native HTML Form Validation

The Project Application page demonstrates native HTML form validation without CSS, JavaScript, external frameworks or a backend.

### Validation Features

- Required form controls
- Minimum and maximum character lengths
- Native email format validation
- Telephone pattern validation
- Required selection menus
- Grouped radio buttons
- Required declaration checkboxes
- Accessible form instructions
- aria-describedby associations
- Native browser validation messages

### Testing Approach

The application form was tested using:

- Positive testing
- Negative testing
- Boundary-value testing
- Input format testing
- Keyboard accessibility testing
- Accessible description inspection
- Regression testing
- Privacy and submission testing

### Demonstration Privacy

The application form is an educational demonstration and does not process real project applications.

Fictional information is used for testing.

Personal-information controls intentionally omit name attributes to prevent their values from being included in the GET submission.

Only the non-personal contact method selection is included in the demonstration submission URL.

### Limitations

Native HTML validation improves input quality but does not replace server-side validation, secure application processing or comprehensive accessibility testing.

No application processing backend is provided.

## Images and Semantic Figures

Faviodolor Portfolio demonstrates the use of informative images and semantic figures throughout an HTML-only multi-page website.

### HTML Image Features

- img elements
- Relative image source paths
- Meaningful alternative text
- Explicit image width and height attributes
- Semantic figure elements
- Visible figcaption elements
- Native lazy loading for selected images
- JPEG photographs and PNG screenshots

### Image Organization

All website images are stored in the images directory using descriptive lowercase filenames.

Root-level HTML documents access images using images/ relative paths.

The nested Project Application page accesses images using ../images/ parent-folder paths.

### Image Optimization

Images were resized and optimized to reduce unnecessary file sizes while preserving appropriate visual quality.

Image proportions were maintained to prevent distortion.

### Accessibility

Informative images include meaningful alternative text describing their relevant visual content.

Semantic figures associate images with visible captions.

Images were reviewed using browser testing, accessibility inspection and different viewport sizes.

### Privacy and Attribution

Images were reviewed for confidential information before publication.

Image ownership, sources and applicable licences are documented in the image attribution register.

No CSS, JavaScript or external visual frameworks were used to implement the images.

## Multimedia Implementation

Faviodolor Portfolio demonstrates native HTML audio and video integration without CSS, JavaScript or external visual frameworks.

### Multimedia Assets

- portfolio-showcase.mp4
- portfolio-showcase.webm
- technology-learning.mp3
- portfolio-captions.vtt
- portfolio-poster.jpg

### HTML Multimedia Features

- Native HTML video and audio elements
- Multiple source elements
- Appropriate media MIME types
- Native playback controls
- Media preload preferences
- Video poster images
- Inline mobile playback
- WebVTT synchronized English captions
- Accessible media names and descriptions
- Expandable descriptive transcripts
- Fallback content
- Direct media download links

### Multimedia Organization

Video, audio and caption files are stored inside the media directory.

The video poster is stored inside the images directory.

Root-level HTML documents use media/ and images/ relative paths.

The nested Project Application page uses ../media/ and ../images/ parent-folder paths.

### Accessibility

The portfolio video includes synchronized English captions and a descriptive transcript.

The technology learning audio includes a complete written transcript.

Native media and transcript controls were reviewed for keyboard accessibility.

### Media Optimization

Video assets were exported using MP4 and WebM formats.

Audio was exported using MP3.

Media file sizes and preload preferences were reviewed to reduce unnecessary initial downloads.

### Multimedia Testing

- Testing included:
- Video and audio playback
- Alternative video format testing
- Caption synchronization
- Transcript functionality
- Relative path verification
- Keyboard accessibility
- Mobile viewport testing
- Negative and regression testing

### What I Learned

I learned how to integrate multimedia using native HTML elements, provide accessible alternatives and organize media assets using correct relative paths.

### Media Licensing and Privacy

Media ownership, sources and applicable publication rights are documented in the multimedia attribution register.

Media assets were reviewed for confidential information before public publication.

## Navigation and Relative Path Testing

Faviodolor Portfolio uses consistent semantic navigation across six HTML documents.

The website demonstrates same-folder, child-folder and parent-folder relative paths.

### Testing Scope

The following features were reviewed:

- Shared navigation links
- Internal hyperlinks
- External hyperlinks
- Same-page fragment identifiers
- Cross-page fragment identifiers
- Email and telephone hyperlinks
- Image resource paths
- Audio and video resource paths
- WebVTT caption paths
- Download hyperlinks
- Keyboard navigation

### Testing Methodology

Testing was performed using Google Chrome, Chrome Developer Tools and a local HTTP server.

Controlled negative testing was conducted to understand broken resource paths and appropriate corrective actions.

Regression testing was performed to ensure that previous website functionality remained intact after corrections.

### Detailed Testing Documentation

The complete navigation testing matrix, test results, defect log and testing limitations are documented in:

[Link Testing Report](LINK-TESTING.md)

### What I Learned

I learned how to identify broken hyperlinks, troubleshoot relative paths, inspect HTTP resource requests, document defects and perform regression testing.

These practices demonstrate the importance of quality assurance and continuous improvement in website development.

## Website Accessibility Audit

Faviodolor Portfolio was reviewed using manual and automated accessibility testing.

The audit referenced relevant WCAG 2.2 Level A and AA success criteria.

### Accessibility Features

- Semantic HTML landmarks
- Logical heading hierarchy
- Unique page titles
- Document language declarations
- Consistent navigation
- Skip to main content links
- Meaningful hyperlink text
- Appropriate image alternative text
- Accessible data tables
- Explicit form labels
- Fieldsets and legends
- Accessible form instructions
- Native HTML form validation
- Appropriate ARIA associations
- Keyboard-accessible controls
- Synchronized video captions
- Accessible multimedia transcripts

### Accessibility Testing Tools

- Chrome Developer Tools Accessibility
- Lighthouse
- NVDA or Windows Narrator
- Manual keyboard testing
- Mobile viewport testing
- Browser zoom testing
- W3C Nu HTML Checker

### Accessibility Audit Documentation

The detailed accessibility audit, testing matrices, Lighthouse results, defect corrections and limitations are documented in:

[Accessibility Audit Report](ACCESSIBILITY-AUDIT.md)

### What I Learned

I learned how semantic HTML improves accessibility and how assistive technologies interpret website content.

I also learned how to inspect accessible names, roles, states, form associations, keyboard navigation and multimedia accessibility.

Automated accessibility testing was combined with manual testing because automated scores alone cannot establish complete accessibility.

### Accessibility Limitations

This website was developed under an HTML-only assignment restriction.

No CSS, JavaScript or external visual frameworks were introduced.

Any remaining accessibility limitations are documented in the audit report.

## HTML-Only Compliance Review

Faviodolor Portfolio was reviewed against the DigiHub Module 02 Final Project requirements.

### Technologies Used

- HTML5
- Native HTML form controls
- Semantic HTML elements
- HTML accessibility attributes
- JPEG and PNG images
- MP4 and WebM video
- MP3 audio
- WebVTT captions
- Markdown documentation

### Compliance Verification

The website source code was inspected for prohibited CSS, JavaScript, inline styles and external frameworks.

The review also covered:

- Complete multi-page structure
- Working navigation
- Relative file paths
- Semantic HTML
- Text and list elements
- Images and captions
- Accessible data tables
- Accessible form controls
- Native form validation
- Multimedia accessibility
- Privacy and media licensing

### Project Quality Assurance Reports

- [Link Testing Report](LINK-TESTING.md)
- [Accessibility Audit](ACCESSIBILITY-AUDIT.md)
- [Requirement Traceability Matrix](REQUIREMENTS-TRACEABILITY.md)

### What I Learned

I learned how to translate assignment requirements into verifiable technical requirements.

I also learned how requirement traceability, source code inspection, defect management and regression testing support software quality assurance.

The compliance review helped prepare the website for final HTML validation and publication.

## Final HTML Validation

All six HTML documents were submitted to the W3C Nu HTML Checker using the File Upload validation method.

Validation tool:
https://validator.w3.org/nu/

| Document | Errors | Warnings | Status |
|---|---:|---:|---|
| index.html | No errors | No | No errors or warnings to show. |
| about.html | No errors | No | No errors or warnings to show. |
| services.html | No errors | No | No errors or warnings to show. |
| blog.html | No errors | No | No errors or warnings to show. |
| contact.html | No errors | No | No errors or warnings to show. |
| pages/application.html | No errors | No | No errors or warnings to show. |

### Validation Evidence

- [Home Page](screenshots/final-validation/01-home-validation.png)
- [About Page](screenshots/final-validation/02-about-validation.png)
- [Services Page](screenshots/final-validation/03-services-validation.png)
- [Blog Page](screenshots/final-validation/04-blog-validation.png)
- [Contact Page](screenshots/final-validation/05-contact-validation.png)
- [Application Page](screenshots/final-validation/06-application-validation.png)

### Quality Assurance Documentation

- [Link Testing Report](LINK-TESTING.md)
- [Accessibility Audit](ACCESSIBILITY-AUDIT.md)
- [Requirement Traceability Matrix](REQUIREMENTS-TRACEABILITY.md)
- [Final HTML Validation Report](FINAL-VALIDATION.md)
- [Submission Evidence Index](SUBMISSION-EVIDENCE.md)

### Lessons Learned

Final HTML validation helped me understand the importance of document conformance, semantic HTML, correct element nesting, valid attributes and systematic debugging.

I also learned that HTML validation must be combined with functional testing, accessibility testing and requirement verification to establish website quality.

# Faviodolor Portfolio

## Project Description

Faviodolor Portfolio is a professional multi-page personal portfolio website developed as part of the DigiHub Module 02 HTML Foundations Final Project.

The website showcases my web development projects, DevOps learning journey, photography, videography, creative media skills and professional collaboration opportunities.

The project was developed using HTML5 only, without CSS, JavaScript, Bootstrap, Tailwind, React or website builders.

## Website Preview

![Faviodolor Portfolio homepage](screenshots/final-browser/01-home-desktop.png)

### Services Page

![Professional services page](screenshots/final-browser/03-services-desktop.png)

### Project Application

![Project application form](screenshots/final-browser/06-application-desktop.png)

## Project Objectives

- Demonstrate foundational HTML5 skills.
- Build a functional multi-page website.
- Implement semantic document structure.
- Use correct relative navigation paths.
- Create accessible tables and forms.
- Integrate images and native multimedia.
- Apply web accessibility principles.
- Validate all HTML documents.
- Document testing and project quality.

## Website Pages

| Page | File | Description |
|---|---|---|
| Home | [index.html](index.html) | Portfolio introduction and featured projects |
| About Me | [about.html](about.html) | Background, values, skills and career goals |
| Services | [services.html](services.html) | Professional services, data table and video |
| Blog | [blog.html](blog.html) | Technology articles and audio reflection |
| Contact Me | [contact.html](contact.html) | Contact information, collaboration and FAQs |
| Project Application | [application.html](pages/application.html) | Accessible demonstration application form |

## Technologies and Tools

### Website Implementation

- HTML5
- Native browser form validation
- Native HTML audio and video
- WebVTT captions

### Development and Testing Tools

- Visual Studio Code
- Google Chrome
- Chrome DevTools
- W3C Nu HTML Checker
- Lighthouse
- Git and GitHub
- Markdown documentation

Development tools were used for building, testing and documenting the project. No CSS or JavaScript is included in the website implementation.

## Project Structure

```text
digihub-html-final-project/
├── index.html
├── about.html
├── services.html
├── blog.html
├── contact.html
├── pages/
│   └── application.html
├── images/
├── media/
├── screenshots/
├── README.md
├── LINK-TESTING.md
├── ACCESSIBILITY-AUDIT.md
├── REQUIREMENTS-TRACEABILITY.md
└── FINAL-VALIDATION.md
```

## HTML Features Demonstrated

### Document Foundations

- HTML5 doctype
- HTML language declaration
- Character encoding
- Viewport metadata
- Page descriptions
- Unique document titles

### Semantic HTML

- header
- nav
- main
- section
- article
- footer
- address
- figure
- figcaption
- details
- summary
- time

### Text and Content

- Logical heading hierarchy
- Paragraphs
- Strong importance
- Emphasis
- Ordered lists
- Unordered lists
- Description lists
- Block quotations
- Citations
- Abbreviations

### Navigation and Hyperlinks

- Internal hyperlinks
- External hyperlinks
- Same-folder relative paths
- Child-folder relative paths
- Parent-folder relative paths
- Fragment identifiers
- Email links
- Telephone links
- Download links
- Skip navigation links
- Current-page identification

### Images and Multimedia

- Meaningful alternative text
- Image dimensions
- Semantic figures and captions
- Lazy loading
- Native audio and video controls
- MP4 and WebM video sources
- MP3 audio
- Video poster images
- WebVTT captions
- Accessible transcripts
- Multimedia fallback content

### Data Tables

- table
- caption
- thead
- tbody
- tr
- th
- td
- Row and column scope attributes

### Accessible Forms

- Text inputs
- Email inputs
- Telephone inputs
- Select menus
- Option groups
- Radio buttons
- Checkboxes
- Textareas
- Explicit form labels
- Fieldsets and legends
- Required fields
- Minimum and maximum lengths
- Pattern validation
- ARIA description associations
- Native submit button

## Relative Path Implementation

| Path Type | Example |
|---|---|
| Same folder | about.html |
| Child folder | pages/application.html |
| Parent folder | ../index.html |
| Image resource | images/workspace.jpg |
| Parent image resource | ../images/project-planning.jpg |
| Media resource | media/portfolio-showcase.mp4 |
| Fragment | #featured-projects |
| Cross-page fragment | index.html#featured-projects |

Relative paths allow the website to operate within its project directory and GitHub Pages repository.

## Accessibility Implementation

Accessibility was considered throughout the development of this website.

The project includes semantic landmarks, meaningful headings, descriptive links, skip navigation, image alternative text, accessible table headers, explicit form labels, grouped controls, native keyboard interaction, captions and transcripts.

Accessibility testing included manual inspection, keyboard navigation, screen reader testing, Chrome DevTools and Lighthouse accessibility audits.

Actual results and limitations are documented in ACCESSIBILITY-AUDIT.md.

## Application Form and Privacy

The project application form is an educational demonstration of native HTML form controls and constraints.

It is not connected to an application processing backend.

Users should provide fictional information only when testing the form.

No passwords, financial information, private documents or confidential applicant information should be entered.

The demonstration contact details are not intended for actual communication.

## Testing and Quality Assurance

The following testing activities were performed during project development:

- Navigation and hyperlink testing
- Relative path testing
- Fragment identifier testing
- Image resource testing
- Audio and video playback testing
- Caption and transcript testing
- Native form validation testing
- Keyboard accessibility testing
- Screen reader testing
- Lighthouse accessibility testing
- Mobile viewport testing
- HTML-only compliance review
- W3C HTML validation
- Regression testing

## Final HTML Validation

Validation tool:
https://validator.w3.org/nu/

Validation method: File Upload

| Document | Errors | Warnings | Status |
|---|---:|---:|---|
| index.html | No errors | No warnings | No errors or warnings to show. |
| about.html | No errors | No warnings | No errors or warnings to show. |
| services.html | No errors | No warnings | No errors or warnings to show. |
| blog.html | No errors | No warnings | No errors or warnings to show. |
| contact.html | No errors | No warnings | No errors or warnings to show. |
| pages/application.html | No errors | No warnings | No errors or warnings to show. |

See FINAL-VALIDATION.md for detailed
validation results and evidence.

## Final Browser Screenshots

| Page | Evidence |
|---|---|
| Home | [Screenshot](screenshots/final-browser/01-home-desktop.png) |
| About Me | [Screenshot](screenshots/final-browser/02-about-desktop.png) |
| Services | [Screenshot](screenshots/final-browser/03-services-desktop.png) |
| Blog | [Screenshot](screenshots/final-browser/04-blog-desktop.png) |
| Contact Me | [Screenshot](screenshots/final-browser/05-contact-desktop.png) |
| Project Application | [Screenshot](screenshots/final-browser/06-application-desktop.png) |

## W3C Validation Evidence

- [Home Validation](screenshots/final-validation/01-home-validation.png)
- [About Validation](screenshots/final-validation/02-about-validation.png)
- [Services Validation](screenshots/final-validation/03-services-validation.png)
- [Blog Validation](screenshots/final-validation/04-blog-validation.png)
- [Contact Validation](screenshots/final-validation/05-contact-validation.png)
- [Application Validation](screenshots/final-validation/06-application-validation.png)

## Quality Assurance Reports

- [Link Testing Report](LINK-TESTING.md)
- [Accessibility Audit](ACCESSIBILITY-AUDIT.md)
- [Requirement Traceability Matrix](REQUIREMENTS-TRACEABILITY.md)
- [Final HTML Validation Report](FINAL-VALIDATION.md)

## Challenges and Solutions

### Relative Path Management

Managing navigation between root-level pages and the application page required careful attention to directory structure.

I addressed this by using correct relative paths and systematically testing navigation across all pages.

### Accessible Form Development

Developing a complete form required careful organization of labels, controls, fieldsets, legends and constraints.

I used native HTML form elements and tested both valid and invalid inputs.

### Multimedia Integration

Integrating audio, video and captions required attention to file formats, resource paths and accessibility.

I organized media assets, used native controls and tested playback and captions.

### HTML Validation

Maintaining valid HTML across six documents required consistent review of document structure and attributes.

I used the W3C Nu HTML Checker and performed regression testing following any corrections.

## Lessons Learned

Through this project, I developed a better understanding of:

1. The importance of semantic HTML.
2. Correct document structure and nesting.
3. Relative paths in multi-page websites.
4. Accessible navigation and hyperlinks.
5. Image alternative text and captions.
6. Accessible data tables.
7. Native HTML forms and constraints.
8. Accessible multimedia integration.
9. Systematic testing and debugging.
10. Professional project documentation.
11. Accessibility and inclusive design.
12. Software quality assurance practices.

The project helped me understand that a website can be meaningful, functional and accessible without relying on CSS or JavaScript for its core structure.

## Learning Resources

- [MDN HTML Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [W3C Nu HTML Checker](https://validator.w3.org/nu/)
- [Web Accessibility Initiative](https://www.w3.org/WAI/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Git Documentation](https://git-scm.com/doc)
- [WHATWG HTML Standard](https://html.spec.whatwg.org/)

## Media Licensing and Attribution

| Asset | Origin | Creator | Source | Licence or Permission |
|---|---|---|---|---|
| images/workspace.jpg | AI-generated | ChatGPT  | ChatGPT  | Aplicable OpenAI usage terms  |
| images/creative-workspace.jpg | AI-generated | ChatGPT  | ChatGPT  | Aplicable OpenAI usage terms  |
| images/web-development.png | AI-generated | ChatGPT  | ChatGPT  | Aplicable OpenAI usage terms |
| images/creative-media.jpg | AI-generated | ChatGPT  | ChatGPT | Aplicable OpenAI usage terms |
| images/devops-learning.jpg | AI-generated | ChatGPT | ChatGPT | Aplicable OpenAI usage terms |
| images/project-planning.jpg | AI-generated | ChatGPT | ChatGPT | Aplicable OpenAI usage terms  |
| images/portfolio-poster.jpg | AI-generated | ChatGPT | ChatGPT | Aplicable OpenAI usage terms |
| media/portfolio-showcase.mp4 | Original work | Faviodolor  | https://faviodolor.pixieset.com, https://github.com/favi-oj | none |
| media/portfolio-showcase.webm | Original work | Faviodolor | media/portfolio-showcase.mp4 | original project  |
| media/technology-learning.mp3 | Original work | voice recording  | https://faviodolor.pixieset.com, https://github.com/favi-oj | original project |
| media/portfolio-captions.vtt | Original work | faviodolor  | Original work  | Original project captions  |

## Running the Website Locally

1. Download or clone the project.
2. Open the project folder in VS Code.
3. Open a terminal in the project root.
4. Run:

   python -m http.server 5500 --bind 127.0.0.1

5. Open http://127.0.0.1:5500/
6. Navigate through the six website pages.

## Project Limitations

This project intentionally uses HTML5 without CSS or JavaScript in accordance with the assignment restrictions.

The website uses native browser styling and does not include a backend, database or real application processing.

HTML validation and automated accessibility scores do not independently guarantee complete accessibility conformance.

## Deployment

## Live Website

[Visit Faviodolor Portfolio](https://favi-oj.github.io/digihub-html-final-project/)

## Published Website Pages

| Page | Live Website |
|---|---|
| Home | [Visit Home](https://favi-oj.github.io/digihub-html-final-project/) |
| About Me | [Visit About](https://favi-oj.github.io/digihub-html-final-project/about.html) |
| Services | [Visit Services](https://favi-oj.github.io/digihub-html-final-project/services.html) |
| Blog | [Visit Blog](https://favi-oj.github.io/digihub-html-final-project/blog.html) |
| Contact Me | [Visit Contact](https://favi-oj.github.io/digihub-html-final-project/contact.html) |
| Application | [Visit Application](https://favi-oj.github.io/digihub-html-final-project/pages/application.html) |

## GitHub Repository

[View Source Code](https://github.com/favi-oj/digihub-html-final-project)

## Deployment Information

- Hosting platform: GitHub Pages
- Deployment source: main branch
- Deployment directory: / (root)
- Website protocol: HTTPS
- Website type: Static HTML5 website
- Deployment status: Published

## Production Quality Assurance

Production testing was performed on the published GitHub Pages website.

See the deployment report for actual navigation, resource, accessibility, form and online validation results.

[Production Deployment Report](DEPLOYMENT-REPORT.md)

## Project Status

- Local development completed.
- Public repository created.
- GitHub Pages website published.
- Production testing: Completed through manual testing.
- Online HTML validation: completed
- Supplementary HTML validation: Six FreeFormatter screenshots showing no errors.
- Accessibility: Recorded Lighthouse scores of 95–96.
- Final project status: Prepared for instructor assessment.

## Acknowledgements

This project was developed as part of the DigiHub HTML Foundations curriculum.

## Project Author

Faviodolor Portfolio
