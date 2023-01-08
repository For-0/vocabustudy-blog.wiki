**Only Vocabustudy Blog Editors will find use from this page. You don't need this if you aren't a blog editor.**

## Creating your Post

We use [Bulma](https://bulma.io) as the UI Kit for the Vocabustudy Blog. We also use Eleventy to make static site generation super easy (says the person who spent hours trying to fix a timezone bug)

To create a post, you'll need to create a Markdown or Pug file in the [posts](https://github.com/For-0/vocabustudy-blog/tree/main/_src/views/posts) folder.

To ensure that your file is detected as a post, add this YAML to the top

```yaml
---
title: Your Post Title
author: Your Github Username
tags:
    - put
    - your tags
    - here
---
```
After that, you can go wild with Markdown. Add images, text decoration, subtitles, code blocks, and more! Be sure to keep it professional.

## Previewing locally

You'll need to clone the repo and install NPM modules. When that's done, run `npm run watch` to start the development server. You should see your post on the front page!

## Pitfalls

### Your post has the same name, and consequently, the same URL as another post

The post URL is determined from the name. If this happens, add
```diff
title: Your Post Title
author: Your Github Username
tags:
    - put
    - your tags
    - here
+post_slug: your-unique-post-url
```
to the YAML

### You need to change the post creation date

Add
```diff
title: Your Post Title
author: Your Github Username
tags:
    - put
    - your tags
    - here
+date: YYYY-MM-DDTHH:MM:00.0 (make sure to type "T" for time)
```
to the YAML

That's all! Save the code, commit, and push the code to GitHub. You're done now! You likely will not need this tutorial Wiki page again, but it's a helpful reminder if you need one.

Happy editing and writing!