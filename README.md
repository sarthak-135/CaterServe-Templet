# CaterServe

A catering landing page built with HTML, Bootstrap and custom CSS. The current template includes a collapsible navigation bar, a headline, a food illustration and two calls to action.

## Run locally

Serve the nested site directory from the repository root with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory CaterServe
```

Open [localhost:8000](http://localhost:8000/). The Bootstrap files are bundled locally. The Playball font loads from Google Fonts.

## Customize

- Edit the navigation and hero in [index.html](CaterServe/index.html).
- Change the theme in [style.css](CaterServe/Static/style.css). It loads after Bootstrap so custom rules can override the defaults.
- Replace [hero.png](CaterServe/Static/image/hero.png) or update the image path and alternative text together. The other images are available for future sections.

## Before publishing

Connect the placeholder links, search icon and booking buttons to real destinations. The template has no booking backend. Check the navigation toggle at phone width and confirm the headline and illustration sit side by side on a wide screen.
