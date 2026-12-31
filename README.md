# Ekene's Portfolio

A personal software developer portfolio built with React, TypeScript, Tailwind CSS, and Vite.

## Live Site

[View Portfolio](https://akmasha.dev/)

## Overview

This portfolio showcases my projects, technical skills, resume, and contact information as a software developer.

The goal of the project is to present my work clearly while demonstrating practical frontend development skills, reusable component structure, and responsive design. 

## Tech Stack

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Cloudflare Pages

## Features

- Responsive multi-page layout
- Home, About, Projects, Project Details, and Contact pages
- Reusable components for layout, navigation, footer, and project cards
- Dynamic project detail pages using React Router
- Custom favicon and page title
- Deployed with Cloudflare Pages

## Local checks and CI

Use Node.js 22.14 or later within the Node 22 release line and npm.

```sh
npm ci
npx playwright install chromium
npm run check
```

`npm run check` runs lint, TypeScript/build checks, unit tests, browser
regressions, and public-link validation. It stops at the first failing stage.

To run individual test suites after a fresh build:

```sh
npm run build
npm run test:unit
npm run test:e2e
npm run test:links
npx playwright show-report
```

Playwright automatically runs browser tests in Chromium at desktop and mobile screen sizes. Tests use the production build in dist, so run npm run build after source changes. Public links that cannot be verified automatically require a manual check.

### Remote review before a pull request

1. Push a numbered issue branch (for example, `31-pre-pr-checks`) to this
   repository. In **Actions → Portfolio checks**, open the `push` run for
   the branch and commit SHA. Both `Branch -` jobs test a fresh build on
   GitHub. You can review the results without running the suite locally.
2. Open a failed job for step logs. The run's **Artifacts** section contains
   `regression-report` and `public-link-report` when Playwright produced
   reports. Broken links fail the check. Review the public-link job's warnings
   and open each inconclusive link manually, even when the job passes.
3. On the same commit, open the **Cloudflare Pages** check. Match **Latest commit**
   to the push SHA and use **Preview URL** for that deployment. **Branch Preview URL**
   moves with the branch. Check the preview response for `X-Robots-Tag: noindex`.
   Anyone with the URL can view the preview. Keep production secrets out of
   preview builds.
4. Repeat after each push. New pushes cancel stale runs on the same branch.
   Once a PR is open, review `Build, lint and regression` and `Public links`
   for the latest proposed merge. These run separately because the merge can
   differ from the branch commit. Branch protection controls merge enforcement.

Pushes to `main` and manual runs (`Manual -` jobs) also run both suites.
Cloudflare Pages deploys production from `main` independently of Actions.
Verify routing and deployment settings on Pages separately.

## Development Focus

While building this portfolio, I focused on:

- Clean React + TypeScript structure
- Reusable UI components
- Responsive design
- Clear project case studies
- Simple deployment workflow

## Author

**Ekene Masha**

- Portfolio: [https://akmasha.dev/]
- GitHub: [https://github.com/mash0040]
- LinkedIn: [www.linkedin.com/in/mashaak]

## License

This project is licensed under the [MIT License](LICENSE).

Anyone is free to use this website as inspiration for their own projects.
