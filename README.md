# Academic website

A minimalist academic homepage built with [Quarto](https://quarto.org/) and hosted for free with GitHub Pages.

## 1. Personalise the content

Search the project for these placeholders and replace them:

- `Your Name`
- `YOURUSERNAME`
- `YOUR-LINKEDIN`
- `YOUR.EMAIL@example.com`

Also review all biography, skills and project descriptions. Keep only statements that accurately describe your background and completed work.

Add your own files:
- `files/CV.pdf`
- Final project reports in `files/`
- Optional profile photo in `images/`

Update the links in `cv.qmd` and the relevant project pages when you add PDFs or code repositories.

## 2. Install Quarto

Install Quarto: https://quarto.org/docs/get-started/

To preview the website locally, open a terminal in this folder and run:

```bash
quarto preview
```

To build the static website:

```bash
quarto render
```

## 3. Create the GitHub repository

Create a **public** repository named exactly:

`YOURUSERNAME.github.io`

Replace `YOURUSERNAME` with your GitHub username.

Upload the contents of this folder to the root of that repository.

## 4. Configure GitHub Pages

The included GitHub Actions workflow publishes the rendered website to the `gh-pages` branch.

In your GitHub repository:
1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **gh-pages** and folder **/(root)**.
4. Save.

The workflow runs when you push to the `main` branch. It can take a few minutes for the first deployment.

## 5. Update the website

Edit `.qmd` files, then commit and push your changes to `main`. GitHub Actions will rebuild and publish the site.

## 6. Important before publishing

- Replace all placeholders.
- Add a real CV PDF or remove the download link until it exists.
- Check every project description and only report completed work/results.
- Do not upload private, confidential or restricted course material.
- Check that your email and public profiles are the ones you want to share.
