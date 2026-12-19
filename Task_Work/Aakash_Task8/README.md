# Laundry Services – CSS-only Mobile Hamburger Menu

## Task
Build a hamburger menu for the mobile view of a Laundry Services website. The menu panel is positioned on the right side of the screen.

## Files
- `index.html` – HTML structure and navigation links
- `style.css` – responsive layout and CSS-only interaction
- `README.md` – project instructions

## Run
1. Open this folder in VS Code.
2. Open `index.html` in a browser, or run it with Live Server.
3. Resize the browser to 600px wide or less.
4. Click the hamburger button to focus it and reveal the menu.

## CSS concept used
The hamburger button and menu panel are siblings inside `.mobile-menu`. The menu is hidden by default using `display: none`. The selector `.menu-button:focus ~ .menu-panel` displays the sibling menu when the button receives focus. `:hover` and `:focus-within` keep it visible while interacting with the panel.

## Limitation
This follows the assignment's CSS-only `:focus` requirement and uses no JavaScript. Focus is not a persistent click-toggle state, so the menu may close when focus moves outside the button and menu. A production-ready persistent toggle generally needs JavaScript or a native HTML disclosure element.
