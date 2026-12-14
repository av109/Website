# My Hugo blog

The source for [my personal blog](https://ayushvblog.netlify.app/). I write posts in Markdown and use the PaperMod theme to turn them into a static site.

Edit articles in `content/posts/` and site settings in `hugo.yaml`. Files under `static/` are copied into the site. Edit the source files instead of the generated pages in `public/`.

## Preview the blog

Install Git and Hugo, then fetch the theme and start the preview from the repository root.

```sh
git submodule update --init --recursive
hugo server -D
```

Open http://localhost:1313. The `-D` flag includes drafts in the preview.
