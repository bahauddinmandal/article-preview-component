# Frontend Mentor - Article preview component solution

This is a solution to the [Article preview component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/article-preview-component-dYBN_pYFT). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the component depending on their device's screen size
- See the social media share links when they click the share icon

### Screenshot

![](./images//screenshot.jpg)

### Links

- Solution URL: [Github](https://github.com/bahauddinmandal/article-preview-component)
- Live Site URL: [netlify](https://bahauddinmandal-apc.netlify.app)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- JavaScript

### What I learned

The main challenge is this project was creating the responsive tooltip logic. The design required two completely different behaviors for mobile and desktop:

1. **Mobile:** An overlay that covers the user infromation bar.
2. **Desktop:** A folating "speech bubble" that appears above the share button.

I managed to solve this using a combination of `position: absolute` and Media Queries.

Here is the CSS logic I usesd to create the "triangle" arrow on the desktop tooltip using CSS borders:

```css
.share-section.active .share-tooltip::after {
  content: "";
  position: absolute;
  top: 100%;
  left: 50%;
  margin-left: -0.5rem;
  border: 0.5rem solid transparent;
  border-top-color: var(--very-dark-grayish-blue);
}
```

## Author

- email - [bahauddin.one@gmail.com](mailto:bahauddin.one@gmail.com)
- Frontend Mentor - [@bahauddinmandal](https://www.frontendmentor.io/profile/bahauddinmandal)
- twitter - [@bahauddinmandal](https://x.com/bahauddinmandal)

## Acknowledgments

A big thank you to Frontend Mentor for providing this challenging and realistic design. It was a great exercise in applying my CSS layout skills
