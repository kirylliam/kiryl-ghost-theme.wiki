### Option to toggle subscription form visibility on the homepage

### Option to toggle subscription button and sign-in link visibility in the header

### Submitting social media profile links and social icons in the header

### Customizable Personal Bio to Homepage

_As a website owner,_
_I want to add a customizable personal bio section to my homepage,_
_So that I can provide visitors with more information about myself or the purpose of my site._

**Technical Notes:**

- Implement as 'homepage_personal_bio' in package.json custom settings.
- Use Handlebars to render the bio in index.hbs conditionally.
- Add appropriate CSS styles through code injection to match post-content styling.

**Feature Description:**
1. Add the paragraph with personal info into <gh-about-content> on the main page, between paragraph 2 and the subscription button.
2. Add custom controls in the admin panel at the home section input for adding content
3. The content uses the same style as in post pages


**Affected files:**
- index.hbs
- package.json

**Code injection**

### Technical Notes:

- Implement as 'homepage_personal_bio' in package.json custom settings.
- Use Handlebars to render the bio in index.hbs conditionally.
- Add appropriate CSS styles through code injection to match post-content styling.

### Feature Description:
1. Add the paragraph with personal info into <gh-about-content> on the main page, between paragraph 2 and the subscription button.
2. Add custom controls in the admin panel at the home section input for adding content
3. The content uses the same style as in post pages


### Affected files:
- index.hbs
- package.json

### Code injection:

`    <!-- Main paraghraph style -->`
    `<style>`
    `.gh-homepage-personal-bio {`
        `font-size: var(--content-font-size);`
        `line-height: 1.7;`
        `font-weight: 480;`
        `margin-top: 20px;`
        `margin-bottom: 20px;`
    `}`

    `.has-serif-font .gh-homepage-personal-bio {`
        `font-family: var(--font-serif);`
    `}`

    `.has-mono-font .gh-homepage-personal-bio {`
        `font-family: var(--font-mono);`
    `}`
    `</style>`