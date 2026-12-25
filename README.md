# Interest and EMI Calculator

Simple interest, compound interest and monthly EMI in a single HTML file.

## Setup

1. Create a new GitHub repository (public, if you're on the free plan).
2. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Add the files, keeping this structure:

   ```
   index.html
   README.md
   .github/workflows/deploy.yml
   ```

4. Push to `main`:

   ```bash
   git init
   git add .
   git commit -m "Add calculator"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPO.git
   git push -u origin main
   ```

5. Watch the run in the **Actions** tab. The site appears at
   `https://USERNAME.github.io/REPO/`.

To redeploy by hand: **Actions → Deploy to GitHub Pages → Run workflow**.

## Calculation notes

- SI = P × r × t
- CI = P × (1 + r/n)^(n×t) − P, including part periods
- EMI = P × i × (1+i)^m / ((1+i)^m − 1), where i = r/12. At 0%, EMI = P/m.
- Results are estimates. Lenders may round differently or add fees.

## Modern Web Development Workflow

**Frontend → GitHub → CI/CD → Hosting → Browser**

- **Frontend:** write and test HTML, CSS and JavaScript locally.
- **GitHub:** commit and push to keep a version history.
- **CI/CD:** GitHub Actions packages and deploys each push to `main`.
  This workflow does not run tests.
- **Hosting:** GitHub Pages serves the static files over HTTPS.
- **Browser:** users open the URL, and all calculations run on their device.
