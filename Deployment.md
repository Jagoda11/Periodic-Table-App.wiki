# Deployment 🚀

The app is deployed to GitHub Pages using GitHub Actions. The deployment process is automated and runs on every push to the main branch.

## GitHub Actions Workflow

Here is the relevant part of the GitHub Actions workflow configuration for deploying to GitHub Pages:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16'

    - name: Install dependencies
      run: npm ci

    - name: Build project
      run: npm run build

    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist
        publish_branch: gh-pages
```

These steps ensure that the latest version of the app is always live and accessible.

## Live Demo 🌐

You can interact with the live application by visiting the following URL:

[Periodic Table App Live Demo](https://jagoda11.github.io/Periodic-Table-App/#/periodic-table)
