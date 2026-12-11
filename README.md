# Personal Profile Website

**Final Project: Personal Profile Website using HTML and CSS**
**Student:** Bernard John Futolan (BSCS-1A)

**Live site:** https://brnardjohn.github.io/profile-website/

## About

A personal profile website built with only HTML and CSS (no JavaScript, no frameworks). Every section has a "How does this section work?" box that explains the code behind it.

## Sections

1. **Home** - name, profile picture, and short introduction
2. **About Me** - personal background
3. **Educational Background** - schools attended, shown as a timeline
4. **Skills** - technical skills (bars) and personal skills (chips)
5. **Hobbies and Interests** - favorite activities as cards
6. **Achievements** - awards and accomplishments
7. **Contact Information** - email and contact details

## Project Files

| File | Purpose |
| --- | --- |
| `index.html` | The structure and content of the page |
| `style.css` | All colors, fonts, spacing, and layout |
| `profile.svg` | The profile picture (or your own photo) |
| `README.md` | This file |

## HTML and CSS Concepts Used

- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `footer`
- **Lists:** `ol` for the timeline, `ul` for skills and achievements
- **Links:** anchor links (`#about`) for navigation and a `mailto:` link for email
- **CSS variables:** colors stored once in `:root` and reused with `var()`
- **Flexbox:** the top bar and skill chips
- **Grid:** the hero layout and the hobby cards
- **Pseudo-elements:** `::before` and `::after` for the timeline dots, skill bars, and photo shape
- **Responsive design:** `clamp()` for text size and a `@media` query for wider screens
- **Animation:** one `@keyframes` animation, turned off for users who prefer reduced motion
- **Accessibility:** `alt` text on images and visible keyboard focus

## How to Run Locally

1. Download the project files.
2. Open `index.html` in any web browser.

Keep `index.html`, `style.css`, and the image together so the links between them work.

## How to Edit

- Change text in `index.html`.
- Change colors at the top of `style.css`, inside `:root`.
- Change a skill bar by editing its `--level` value in `index.html`, for example `style="--level:70%"`.

## Deployment

Hosted for free on GitHub Pages from the `main` branch, root folder.
