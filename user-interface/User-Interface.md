# General Layout

## Header
- [ ] do not move the content based on the display of the left/right bars.
- [ ] add a "no workspace selected" in the menu when on desktop (to explicit the icon)
- [ ] add an icon to the "administration" link. Maybe we don't need the label ?

### User menu
- [ ] display the avatar of the user in the top bar. It's a common feature in applications (Google, GitHub, Sensio, etc.).
- [ ] do do not display the full name (if we really want it, we might display it in the dropdown like GitHub) : this info is not important and it can break the display if User has a long name.

### User messages

## Sidebars

For now, the sidebars are fully animated using JS code.
The animation is very simple so it can be done using only CSS.
The most important advantage of using CSS is that a custom theme will be able to configure/change the animation.
For example, a theme could want to only display the title of the hovered tool instead of displaying the full menu.

### Left bar

### Right bar
There is a right bar implemented with the same system than the left one. It seems to be never used.
Is it planned to use it ? For what ? If no, I think we can remove it and simplify the twig/js code of the left bar.

## Page
### Breadcrumb
### Title
### Actions

### Content

## Footer

# Icons

# Common best practices