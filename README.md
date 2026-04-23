# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

Set up steps: Create styles.css, link it in the head of the html, link the font in the head as well. Move the provided styles to styles.css and delete the style tag. Write the custom variables and the universal reset in styles.css.

Working on the HTML: Create a main element to hold the content, and make it a flex-container in order to center the content on the page. The create a section element to be the grid container. Within section.grid-container, create five article elements, one for each review card. Each article.card contains 3 direct children: a div.flex-container.user to hold the user's picture, name, and "Verified Graduate" text; a p element to hold the short, bold quote; and another p element to hold the review text.

Styling: Set the overall styles for the body and the main element, then set the styles for .grid-container and .flex-container element; those are mainly styles related to grid or flexbox. Then work my way down the card setting the rest of the styles such as background-color, border-radius, font-size etc. I used the :nth-child() pseudo-class to target the individual cards since (almost) all of them had different background colors. Then I went back through each element starting at the top and tweaked the margins, mainly margin-bottom, to get things spaced correctly. Lastly I did the media query for large screens, which involved changing the grid-template for the grid-container, and changing and reassigning the columns/rows to the different cards. I had some trouble getting the grid to look proportional to the example and I'm still not confident it's going to line up very well, but regardless of whether or not it matches perfectly I can see that I succeeded in making the layout responsive to different screen sizes.

### Built with

HTML and CSS, including Grid; no CSS frameworks or JS

### What I learned

I guess on some level I already had a vague idea of this, but I learned that when using the height and width properties on grid items, setting 100% does not make the element 100% the height/width of the parent container like it normally would; instead it makes the element 100% the height/width of whichever row or column(s) that element spans. This was crucial for making it so that the cards fill up the space of the grid as the design adjusts to different screen sizes. Otherwise, the cards would adjust themselves and "break" the grid, with some being too long or too wide and others too small depending on how much content they held. Using 100% height and width make it so that the smaller cards simply take on extra blank space in order to fill up the empty space in the grid and keep all the cards lined up cleanly within the box formed by the grid.

### Continued development

In the future I want to continue working on my grid skills, and also get a better grasp of using the clamp() function. Whenever I use clamp I tend to run into some issues with not being able to size the primary content container how I want to, especially when I start working on the media query; I think part of the issue is setting padding on the main in addition to using clamp throws me off. It might be better to simply not set padding on the main and instead integrate the desired padding into the preferred clamp value (ie, 100% - padding).

## Author

- Frontend Mentor - [@leven-carr](https://www.frontendmentor.io/profile/leven-carr)
- GitHub - [@leven-carr](https://github.com/leven-carr)
