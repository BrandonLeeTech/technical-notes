# Automation Testing Notes: Appium, API Testing, Docker, and CI/CD

This repository collects notes on Appium automation, API testing, test reporting, Android ADB troubleshooting, Python and Docker environments, and CI/CD maintenance.

## Browse the Notes

Visit the [Automation Testing Notes site](https://brandonleetech.github.io/technical-notes/) to read the published articles.

## Preview Locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

After the server starts, open `http://127.0.0.1:8000` in your browser. To build the site locally, run:

```bash
mkdocs build --strict
```

## Deployment

GitHub Actions runs a build check when you open a pull request or push to `main`. To publish the site, go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**. Then go to **Settings → Secrets and variables → Actions → Variables** and add the repository variable `PUBLISH_PAGES=true`. Without this variable, the workflow builds the site but does not publish it.

## Project Structure

- `docs/`: Markdown notes and images
- `mkdocs.yml`: MkDocs theme and navigation configuration
- `.github/workflows/pages.yml`: GitHub Actions workflow for building and deploying the site
- `requirements.txt`: MkDocs build dependencies
