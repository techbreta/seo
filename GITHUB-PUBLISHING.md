# GitHub publishing notes

[← SEO hub](README.md) · [Storefront catalog](STOREFRONT-TEMPLATE-CATALOG.md)

## Folder contents

The seo folder contains Markdown files only:

~~~
seo/
├── README.md
├── PLATFORM-SEO.md
├── SEO-CONTENT-TEMPLATES.md
├── STOREFRONT-TEMPLATE-CATALOG.md
└── GITHUB-PUBLISHING.md
~~~

Links between files in this folder are relative, so GitHub keeps them working
after this folder is pushed. Links to frontend, template and worker source files
point directly to their existing BretaCommerce repositories.

## Before you push

- [ ] Replace any [placeholder] text in content briefs before using it on the
  live site.
- [ ] Review the final production domain in the frontend SEO configuration.
- [ ] Create an empty GitHub repository for this seo folder, or commit the
  folder into an existing documentation repository.

## Suggested standalone push

Run these commands from the seo folder after you create an empty GitHub
repository. Replace [your-repository] with its name; the GitHub account is
[techbreta](https://github.com/techbreta).

~~~
cd seo
git init
git add *.md
git commit -m "docs: add BretaCommerce SEO playbook"
git branch -M main
git remote add origin https://github.com/techbreta/[your-repository].git
git push -u origin main
~~~

The source links remain valid because they point to the existing BretaCommerce
frontend, template and edge-worker repositories.

