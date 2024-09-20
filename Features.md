### Customizable Personal Bio to Homepage

_As a website owner,_
_I want to add a customizable personal bio section to my homepage,_
_So that I can provide visitors with more information about myself or the purpose of my site._

**Affected files:**
- index.hbs
- package.json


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

**Code injection:**

    <!-- Social icons font awesome styles -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
    .gh-head-social {
        display: flex;
        align-items: center;
        margin-right: 15px;
    }
    .gh-head-social a {
        color: var(--color-darkgrey);
        margin-right: 10px;
        font-size: 18px;
        transition: color 0.2s ease;
    }
    .gh-head-social a:hover {
        color: var(--color-primary);
    }
    </style>
    
    <!-- Personal bio paraghraph style -->
    <style>
    .gh-homepage-personal-bio {
        font-size: var(--content-font-size);
        line-height: 1.7;
        font-weight: 480;
        margin-top: 20px;
        margin-bottom: 20px;
    }
    
    .has-serif-font .gh-homepage-personal-bio {
        font-family: var(--font-serif);
    }

    .has-mono-font .gh-homepage-personal-bio {
        font-family: var(--font-mono);
    }
   .gh-homepage-personal-bio a {
        color: var(--ghost-accent-color);
        text-decoration: underline;
    }
    .gh-homepage-personal-bio a:hover {
        opacity: 0.8;
    }
    </style>

    <!-- H1 and key-reel style -->
    <style>
    .gh-about-primary {
        display: flex;
        flex-direction: column;
        align-items: flex-start;
    }

    .gh-about-primary .key-reel {
        color: var(--ghost-accent-color);
        font-weight: normal;
        font-size: 0.7em; /* Adjust this value to make it smaller */
        margin-top: 0.5em; /* Adds some space between the lines */
    }
    </style>
    <!-- H2 featured posts style -->
    <style>
    .c-title-bar {
        display: flex;
        align-items: center;
        gap: 20px;
        margin-bottom: 40px;
        margin-top: 40px;
    }

    .c-title-bar__title {
        font-size: clamp(3.2rem, 2.4rem + 2.5vw, 5.2rem);
        font-weight: 800;
        margin: 0;
        white-space: nowrap;
    }

    .c-title-bar__divider {
        flex-grow: 1;
        height: 4px;
        background-color: #15171A;
    }

    .has-serif-font .c-title-bar__title {
        font-family: var(--font-serif);
    }

    .has-mono-font .c-title-bar__title {
        font-family: var(--font-mono);
    }
    </style>



### Option to toggle subscription form visibility on the homepage

### Option to toggle subscription button and sign-in link visibility in the header

### Submitting social media profile links and social icons in the header