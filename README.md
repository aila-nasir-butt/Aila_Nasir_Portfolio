# Aila Nasir — Updated Existing Portfolio

This update keeps the original dark/pink/purple visual identity and adds missing OEL sections and technical requirements.

## Files
- `index.html` — updated portfolio sections and Bootstrap 5 integration
- `style.css` — original custom CSS plus added styles
- `script.js` — original interactions plus contact form validation
- `scss/` — complete Sass source, variables, nesting, mixins, partials and entry point
- `assets/AILA_NASIR_CV.pdf` — starter CV based on known details
- `assets/CodeAlpha_Frontend_Development_Certificate.pdf` — uploaded CodeAlpha completion certificate
- `images/profile.png` — close-up crop of the uploaded profile photo
- `images/` — illustrative project preview SVGs (not actual screenshots)

## Run
Open `index.html` with VS Code Live Server. Bootstrap 5, Google Fonts and Font Awesome load from CDNs, so internet is required for those external resources.

## Important items to personalize before submission
1. The uploaded profile photo has been cropped to a closer square portrait for the circular hero frame; the original appearance has not been retouched.
2. Education has clearly marked prompts for your college name, study dates, enrollment year and verified achievements. Fill them with accurate information.
3. The four SVG project images are labelled illustrative previews, not screenshots of the actual running projects. Replace them with genuine screenshots from your projects for full compliance.
4. The Image Gallery repository URL supplied by you is now linked. A Calculator repository URL was not supplied, so the Calculator is listed in the internship tasks rather than as a separate project card.
5. Check the CV, confirm all details and update the PDF if required.
6. Contact form uses FormSubmit and includes Name, Email, Subject and Message with browser validation. FormSubmit may require email activation/confirmation before first use.

## Compile SCSS
Install Dart Sass, then run from this folder:
`sass scss/main.scss scss/main.css`
The live website currently loads `style.css`, which retains the original design and includes the OEL additions. The SCSS entry point imports the full portfolio stylesheet and the organized partials, so it can be compiled as a full Sass build.
