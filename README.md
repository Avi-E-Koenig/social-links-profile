# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive social links profile card: avatar, name, location, a short bio and five social links. It scales from 320px phones to desktop, and every link has matching hover and keyboard-focus states.

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Social links profile card on a dark background](./screenshot.png)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/social-links-profile-with-semantic-nav-variable-font-and-figma-tokens-_K_oNHifPN)
- Repository: [GitHub](https://github.com/Avi-E-Koenig/social-links-profile)
- Live Site URL: [avi-e-koenig.github.io/social-links-profile](https://avi-e-koenig.github.io/social-links-profile/)

## My process

Values come from the Figma file (colors, three text presets, spacing, radii and the hover state). I verified the build by measuring the rendered card against the Figma frames: 384×611 on desktop and 327×579 on mobile, with every element at its design position.

### Built with

- Semantic HTML5 markup (`article`, `header`, labelled `nav`, list of links)
- CSS custom properties mirroring the Figma tokens
- CSS Grid
- Self-hosted variable font (`@font-face` with a weight range)
- `prefers-reduced-motion` for the hover transition

### What I learned

**Links that look like buttons are still links.** They navigate to other pages, so they stay `<a>` elements. Grouping them in a labelled `nav` with a list gives screen-reader users a landmark and an item count ("list, 5 items"):

```html
<nav class="profile__links" aria-label="Jessica's social profiles">
  <ul role="list">
    <li><a class="profile__link" href="#">GitHub</a></li>
    …
  </ul>
</nav>
```

**One token for a responsive spacing change.** The card padding is the only layout difference between mobile and desktop, so a single custom property changes at the breakpoint:

```css
:root {
  --card-padding: var(--space-300); /* 24px */
}

@media (min-width: 30em) {
  :root {
    --card-padding: var(--space-500); /* 40px */
  }
}
```

### What tripped me up

**Hover and focus share a color but not a job.** Reusing the green hover style for `:focus-visible` matches the design, but a color change alone is easy to miss when you navigate by keyboard. I added a green outline with an offset so the focused link stands out from the card even before you notice the fill.

**`list-style: none` can hide the list from VoiceOver.** Safari drops list semantics when list styling is removed, so the item count disappears. Adding `role="list"` keeps it, and the reset only targets `ul[role="list"]` to make that intent explicit.

### Continued development

- Test the profile with an actual screen reader (VoiceOver and NVDA) instead of relying on the accessibility tree alone.
- Use real `href`s with `rel="me"` for a personal profile page, which some platforms use to verify identity.

### Useful resources

- [MDN – `<nav>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/nav) - When a group of links deserves a landmark.
- [Scott O'Hara – "Fixing" lists](https://www.scottohara.me/blog/2019/01/12/lists-and-safari.html) - Why `role="list"` is needed after removing list styles.

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the structure and reviewed the result; Claude drafted the markup and CSS, pulled exact values from the Figma file, and ran the checks.
- Verification was tool-driven: computed-geometry comparison against the Figma frames, screenshots at 1440/375/320px, automated hover and keyboard tab-order checks, and WCAG contrast calculations (every pair at least 10:1).

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
