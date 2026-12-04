# GeorgeG518.github.io

This site is built with GitHub Pages and Jekyll. The main pages share
`_layouts/default.html` and `site.css`; edit `_data/navigation.yml` to change
the navigation. The graphics demos retain their existing standalone pages and
stylesheet.

To add a page, create an `index.html` in a new directory with Jekyll front
matter specifying `layout: default` and a `title`. Add a link from
`pardon-our-dust/index.html` to use that page as a starting point for new
content. To also add it to the main navigation, add an entry to
`_data/navigation.yml` and set the page's `nav` to the same `key`.

The site stays static rather than using MUI, which requires a React build
setup. GitHub Pages builds the Jekyll pages when changes are published.
