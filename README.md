# My Profile Card

This is a personal profile card built with semantic HTML and CSS.

## CSS Properties I Found Confusing

1. **`box-sizing: border-box`**: Initially, I struggled with understanding why adding padding would make my card wider than intended. I resolved this by learning that `border-box` includes padding and border inside the element's total width, which makes sizing much more predictable.

2. **`object-fit: cover`**: When I added my profile photo, it looked stretched inside the circle. I discovered that `object-fit: cover` crops the image to fill the container while maintaining aspect ratio, which fixed the distortion issue perfectly.

3. **Flexbox `gap` property**: I used to rely on margins to space out social icons, which was messy. Learning to use `display: flex` with `gap` provided a cleaner, more maintainable way to add consistent spacing between items.

## How to View

Simply open `index.html` in any modern web browser.

## Technologies Used

- HTML5 (Semantic Elements)
- CSS3 (Flexbox, Box Model, Responsive Design)
- Font Awesome (Icons)
- Google Fonts (Typography)
