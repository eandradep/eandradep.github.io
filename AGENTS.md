# Repository Guide

## Overview

This repository is a static GitHub Pages portfolio site. The page is implemented directly in `index.html`; it uses vendored Bootstrap, jQuery, and Rubik theme assets under `assets/`.

## Layout

- `index.html` is the only page and the primary place for content, structure, and asset references.
- `assets/css/` contains site, theme, and third-party stylesheets.
- `assets/js/` contains site behavior and vendored JavaScript libraries.
- `assets/img/` and `assets/fonts/` contain images, icons, and web fonts referenced by the page and stylesheets.

## Editing Guidelines

- Keep the site dependency-free: do not add a build system or package manager for small content or styling changes.
- Preserve relative asset paths and use lowercase filenames that match the existing files exactly.
- Prefer editing `assets/css/cssFile.css` for site-specific styling; avoid changing vendored library files unless the task explicitly requires it.
- Treat files such as Bootstrap, jQuery, and the Rubik theme as third-party assets; minimize modifications to them.
- Keep markup semantically valid and provide meaningful `alt` text for new images.

## Verification

There is no automated test or build command. For changes, open `index.html` in a browser (or serve the repository with a simple static HTTP server) and check:

- Desktop and narrow viewport layouts.
- Navigation scrolling and animation behavior.
- Browser console for missing assets or JavaScript errors.
- Updated links, copy, and images.

## Scope

Avoid committing generated editor metadata or unrelated asset churn. Keep changes focused on the requested page content or presentation.
