# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Desktop](desktop.png)
![Active](active.png)
![Phone](phone.png)

### Links

- Solution URL: [Solution](https://github.com/KarolMazurkiewicz/blog-preview-card)
- Live Site URL: [Live](https://jazzy-otter-3e7a84.netlify.app)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (colors stored as variables)
- Flexbox
- Self-hosted fonts with `@font-face` (Figtree 500 and 800)
- Fluid width with `width: 100%` and `max-width`

### What I learned

**1. One typo can break a whole CSS rule.**
I wrote `*after` instead of `*::after` in my reset. A single invalid selector in a list makes the entire rule fail silently, so `box-sizing: border-box` did not apply and my card was wider than I set it. I learned to check the Styles panel in DevTools to see whether a rule is applied.

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

**2. Centering the card on the page.**
Instead of giving `main` a height of `100vh`, I made `body` a flex container and let it center `main`. Using `min-height` instead of `height` lets the page grow if the content is taller than the screen.

```css
body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 1rem;
}

main {
  width: 100%;
  max-width: 380px;
}
```

**3. Flexbox in a column.**
In a column, `align-items` controls the horizontal position. That is why everything was centered, and why I used `align-self: flex-start` to move single elements to the left.

**4. Spacing and `rem`.**
I learned how to measure spacing in Figma (Alt + hover), how to read the spacing scale (4, 8, 12, 24px), and that `1rem` equals 16px by default, which makes text scale with the user's browser settings.

**5. Hover and focus states.**
Keyboard users do not use the mouse, so interactive elements need a focus style as well. I used `:focus-visible` and learned not to remove the outline without replacing it with a visible one.

**6. Hard shadows with `box-shadow`.**
A shadow with no blur gives the card a sharp, offset look:

```css
box-shadow: 8px 8px 0 var(--gray-950);
```

### Continued development

- Add media queries and compare the card with the desktop (1440px) design.
- Move spacing to a single place with `gap` instead of many `margin` and `padding` values on separate elements.
- Use exact values from the Figma file for font sizes, spacing and the avatar.
- Improve color contrast of the hover state (yellow text on a white background is hard to read).
- Test the layout from 320px up to large screens.

### AI Collaboration

I used Claude (in the chat and planned to use it in VS Code) as a learning partner.

- **How I used it:** to explain the style guide and README in my own language, to understand CSS concepts (`rem`, `box-shadow`, flexbox alignment, `@font-face`), to read spacing from Figma, and to review my HTML and CSS.
- **What worked well:** getting explanations and hints for each problem, then writing the code myself. Reviews of my code helped me find the `*after` typo and accessibility issues like the focus outline.
- **What I would do differently:** check the design and DevTools first, and try to solve a problem on my own before asking.

## Author

- GitHub - [Karol Mazurkiewicz](https://github.com/KarolMazurkiewicz)
- Frontend Mentor - [@KarolMazurkiewicz](https://www.frontendmentor.io/profile/KarolMazurkiewicz)
