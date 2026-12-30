# Dipo — personal site

## Publish a new article

1. Copy `ARTICLE_TEMPLATE.md` to `content/posts/your-article-title.md`, replacing the name with a short, hyphenated slug.
2. Set `title`, `date` (YYYY-MM-DD), and an optional description and tags. Write your article below the second `---`. Set `showToc: true` to display a table of contents.
3. When ready to publish, set `draft: false` and commit the Markdown file to `main` (or merge a pull request).
4. GitHub Actions builds and deploys the site. The post automatically appears at `/posts/` and has its own URL.

You can also create a draft locally with:

```bash
hugo new content content/posts/my-article.md
hugo server --buildDrafts
```

For images stored alongside an article, make a folder such as `content/posts/my-article/`, put your Markdown in `index.md`, and place your images in the same directory. Reference them using relative Markdown links such as `![Diagram](diagram.png)`.

The repository is public: `draft: true` prevents a post from appearing on the built website, but does NOT make the Markdown source private. Keep confidential or unfinished ideas locally until you are ready to push them.

## Layout

- `layouts/index.html`: homepage
- `layouts/posts/list.html`: chronological writing index
- `layouts/posts/single.html`: article template
- `static/css/writing.css`: shared writing styles
- `archetypes/posts.md`: template for the Hugo CLI
- `ARTICLE_TEMPLATE.md`: copyable template for manual uploads

The old empty test posts are retained as unpublished drafts.
