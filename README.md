# Launching Your First Website in 30 Minutes

**Live Site:** https://satadrunayak.github.io/my-first-site/

A step-by-step guide to building a simple HTML/CSS website and deploying it live on **GitHub Pages** with a free `.github.io` domain and automatic HTTPS.

---

## Prerequisites
- A free [GitHub](https://github.com) account
- [Git](https://git-scm.com) installed locally
- A code editor (e.g., VS Code)

---

## Step 1: Create Your Project Files (5 mins)
Create a folder named `my-first-site` and add two files: `index.html` and `style.css`.

- **`index.html`** defines the page structure, heading, description, and button link.
- **`style.css`** styles the page with a centered dark card layout and responsive spacing.

## Step 2: Preview Locally (3 mins)
Open `index.html` directly in a browser (or use the **Live Server** extension in VS Code) to verify the layout, styling, and links before deploying.

## Step 3: Create a GitHub Repository (4 mins)
1. Click **+** → **New repository** on GitHub.
2. Name it `my-first-site` and set visibility to **Public**.
3. Click **Create repository**.

## Step 4: Push Code to GitHub (5 mins)
Run the following commands inside your project folder:

```bash
git init
git add .
git commit -m "Initial website launch"
git branch -M main
git remote add origin [https://github.com/SatadruNayak/my-first-site.git](https://github.com/SatadruNayak/my-first-site.git)
git push -u origin main
