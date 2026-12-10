# Consent Event Registration Form

Interactive prototype showing how privacy and consent statements appear in an event registration form, for both the recruiter who sets up the form and the candidate who fills it out.

Sample content only. The company name, event and privacy statements are placeholders.

## Views

Use the switch at the top right to move between views.

**Recruiter view.** The form setup screen. In place of editable consent options, a callout says the privacy statements set up by the privacy admin will appear in the Disclaimer & Consent section. **Preview** (left of **Save**) opens the complete registration form with the statements under their four subsections: Data Processing, Future Opportunities, Recruitment Marketing, and SMS/WhatsApp Transactional.

**Candidate view.** Event page, then **Register Now**, then the full registration form with the Disclaimer & Consent section above the submit button. All four subsections must be completed. If one is skipped, submitting highlights it, shows a message under it, lists every problem in a summary above the button, and moves focus to the first one. A valid submit shows a confirmation with a recap of the consent choices.

A **Fill sample details** button in the prototype bar fills the plain fields for quick demos.

## Run it

Open `index.html` in a browser. There is no build step. Poppins loads from Google Fonts and falls back to a system font offline.

Deep links: `#recruiter-view` and `#candidate-view`.

## Edit it

Everything lives in `index.html`.

- `PRIVACY` defines the four statements and which are required (`required: true`).
- `FIELDS` defines the registration fields.
- `EVENT` defines the sample event.
