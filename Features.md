### Option to toggle subscription form visibility on the homepage

### Option to toggle subscription button and sign-in link visibility in the header

### Submitting social media profile links and social icons in the header

### Customizable Personal Bio to Homepage

_As a website owner,_
_I want to add a customizable personal bio section to my homepage,_
_So that I can provide visitors with more information about myself or the purpose of my site._

**Technical Notes:**

- Implement as 'homepage_personal_bio' in package.json custom settings.
- Use Handlebars to conditionally render the bio in index.hbs.
- Add appropriate CSS styles through code injection to match post-content styling.