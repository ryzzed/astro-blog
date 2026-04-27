# How to Add New Blog Posts

## Quick Start

All blog posts live in `src/content/blog/`. Each post is a `.md` or `.mdx` file.

## Creating a New Post

1. Create a new file in `src/content/blog/`:
   ```
   src/content/blog/your-post-slug.md
   ```

2. Add the required frontmatter at the top:
   ```markdown
   ---
   title: 'Your Post Title'
   description: 'A short description (used for SEO meta and post cards)'
   pubDate: 'Jan 15 2025'
   heroImage: '../../assets/blog-placeholder-1.jpg'
   ---

   Your content here...
   ```

3. Write your content in Markdown below the frontmatter.

## Using MDX (for interactive components)

Rename the file to `.mdx` and import Astro/React components:

```mdx
---
title: 'Interactive Post'
description: '...'
pubDate: 'Jan 15 2025'
---

import MyComponent from '../../components/MyComponent.astro';

<MyComponent />

Rest of your markdown content...
```

## Frontmatter Fields

| Field         | Required | Description                                    |
|---------------|----------|------------------------------------------------|
| `title`       | Yes      | Post title (shown in list and single post)     |
| `description` | Yes      | Short description for SEO and post cards       |
| `pubDate`     | Yes      | Publication date (e.g. `Jul 08 2024`)          |
| `updatedDate` | No       | Last updated date                              |
| `heroImage`   | No       | Path to hero image (relative from post file)   |

## Updating Site Metadata

Edit `src/consts.ts` to update the site title and description.

## Local Development

```bash
npm install
npm run dev     # starts dev server at http://localhost:4321
npm run build   # builds production output to /dist
npm run preview # preview the production build locally
```

## Deployment

The blog auto-deploys to Netlify on every push to `main`. The build command is `npm run build` and the publish directory is `dist/`.
