# rogersm94.github.io

Personal site, built with Jekyll and served by GitHub Pages.

## Writing a post

1. Run `bin/new-post <category> <title>`, for example:

       bin/new-post recipes "Weeknight chili"

   The category (`recipes`, `restaurants`, or `technical`) decides which page
   the post appears on.
2. Fill in the new file in `_posts/`. It starts as a copy of the matching file
   in `_templates/`.
3. Commit and push to `main`.

The recipe and restaurant fields (`prep_time`, `rating`, and so on) are all
optional; delete any you don't want. Put unfinished posts in `_drafts/`
(no date needed in the filename) and they won't be published.

## Previewing locally

With Ruby and Bundler installed:

    bundle install
    bundle exec jekyll serve --drafts

Then open <http://localhost:4000>.
