# garretmeier.com

GitHub Pages builds this site with Jekyll and publishes it on every push to `main`.

## Writing a post

1. Copy `_drafts/example-post.md` to a new file in `_drafts/` and write in Markdown.
2. Put any images in `img/posts/` and reference them as `/img/posts/name.png`.
3. To publish, move the file to `_posts/YYYY-MM-DD-some-title.md` and push to `main`.

The post appears at `/blog/some-title/` and at the top of the list on the home page. Posts dated in the future stay hidden until a build runs on or after that date.

## Previewing locally

```sh
bundle exec jekyll serve --drafts
```
