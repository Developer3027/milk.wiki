The navbar is pretty straight forward. Placed at the top of the page with links and some functionality for both mobile and users. Things of note are what follows.

### Stimulus

I found a video playlist on Tailwind and Rails from [Super Rails](https://www.youtube.com/playlist?list=PLdTytUiloS15uiUQ31o8a_rlhO1cNyohZ) that used javascript per the stimulus package in Rails. The similar method is used in the [Pet Rescue](https://github.com/rubyforgood/pet-rescue) project. The javascript allows for closing the menu on click of the hamburger, outside of the menu, and on pressing the escape key. His direction includes preventing the default action in the main close function, which is common when dealing with the browser, but for my case, this created a problem. The home screen includes a sign in form that utilizes Devise functionality. The e.preventdefault() action created an click error on the submit button that never threw a code. This took a moment to find, especially seeing that the two features, (hamburger and form), were integrated a week apart.

### Tailwind

The various mobile aspects like what to show, when, and how much is handled with Tailwind. Tailwind has a mobile first approach. So once one gets the head around that it is a dream to work with.

### Design

I created the design in Figma. I used a image of the pip boy display from Fall Out for the concept. Once I got to creating it I found that the black navbar was probably not gonna cut it. The Hermit+ part will look and feel nothing like the old computer screen layout. The avatar for the user and the MILK icon are svg.