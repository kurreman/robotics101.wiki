# GitHub Wiki Best Practices Guide

This guide covers the best way to use your GitHub Wiki, including correct syntax and advanced features.

## 1. Internal Linking
When linking to other pages in your wiki, **do not** include the `.md` extension.

- **Correct:** `[Page Name](Page-Name)`
- **Incorrect:** `[Page Name](Page-Name.md)`

GitHub Wikis serve the rendered content, and adding `.md` will often take you to the raw source code instead of the styled page.

## 2. Image Syntax
Always use **relative paths** for images stored in your repository. Absolute paths starting with `/` will fail because the wiki is served from a subpath on GitHub.

- **Correct:** `![Alt Text](images/my-image.png)`
- **Incorrect:** `![Alt Text](/images/my-image.png)`

> [!TIP]
> Keep your images in an `images/` folder at the root of your wiki repository to keep things organized.

## 3. Custom Sidebar and Footer
You can add a persistent sidebar or footer to all pages in your wiki by creating special files:

- **`_Sidebar.md`**: Content in this file will appear on the right side of every page. Use it for navigation links.
- **`_Footer.md`**: Content in this file will appear at the bottom of every page. Use it for copyright information or global links.

## 4. Useful Wiki Features
- **Table of Contents**: GitHub automatically generates a table of contents for pages with multiple headers, but you can also manually create one using links to headers: `[Section 1](#section-1)`.
- **Code Blocks**: Use triple backticks for syntax highlighting:
  ```python
  print("Hello, Robotics!")
  ```
- **Alerts**: Use GitHub-style alerts for important notes:
  > [!NOTE]
  > This is a helpful note.

## 5. Local Workflow
Working locally is often faster than using the web interface:

1. **Clone**: `git clone https://github.com/kurreman/robotics101.wiki.git`
2. **Edit**: Use your favorite text editor.
3. **Commit & Push**:
   ```bash
   git add .
   git commit -m "Updated wiki documentation"
   git push
   ```
