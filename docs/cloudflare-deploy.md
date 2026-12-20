# Deploy to Cloudflare Pages

This project is a static website built with HTML, CSS, and JavaScript.
It does not require a frontend framework or a build process.

## 1. Project information

- GitHub repository: https://github.com/ratana-tech/KhmerBizTechSolution
- Production branch: `main`
- Hosting target: Cloudflare Pages
- Deployment method: Git integration
- Framework: None

The Git repository and local project have already been created.
Do not run `git init` or create another repository.

## 2. Connect GitHub to Cloudflare Pages

1. Sign in to the Cloudflare dashboard.
2. Open **Workers & Pages**.
3. Choose the option to create an application or Pages project.
4. Select **Import an existing Git repository**.
5. Connect or authorize your GitHub account if requested.
6. Select `ratana-tech/KhmerBizTechSolution`.
7. Select **Begin setup**.

## 3. Build configuration

Use these settings:

| Setting | Value |
|---|---|
| Project name | `khmerbiztechsolution` (if available) |
| Production branch | `main` |
| Framework preset | None |
| Build command | Leave blank |
| Build output directory | `.` |
| Root directory | Repository root (default) |

The `.` output directory means the repository root, where `index.html` and the website assets are located.

Review the settings before selecting **Save and Deploy**.

## 4. Automatic deployments

After Git integration is configured, Cloudflare Pages can automatically deploy updates pushed to the connected repository.

- Commits pushed to `main` trigger production deployments.
- Other branches can be used for preview deployments.
- Check the deployment status and logs in the Cloudflare dashboard.

Do not push changes until the local files have been reviewed and approved.

## 5. Website verification checklist

After the first deployment, verify:

- Homepage loads correctly.
- English and Khmer language switching works.
- Navigation links lead to the correct sections.
- Mobile navigation works.
- About, Services, Research, and Contact sections display correctly.
- Images and stylesheets load successfully.
- The website works on both desktop and mobile screens.
- The top-level `index.html` is served correctly.
- The custom `404.html` page is displayed for missing pages.

## 6. Important website files

- `index.html`: Main website page.
- `css/`: Stylesheets.
- `js/`: JavaScript functionality.
- `assets/`: Images and other static assets.
- `_headers`: HTTP response headers and caching rules.
- `404.html`: Custom not-found page.

## 7. Custom domain

A Cloudflare Pages project receives a `pages.dev` subdomain.

A custom domain can be configured later from the Pages project under **Custom domains**. Domain and DNS configuration may require additional setup.

## 8. Contact form - future development

This is currently a static website. HTML alone cannot send contact messages to an email inbox or store submissions.

A working contact form will need a backend, such as a Cloudflare Pages Function, or an appropriate form service.

This functionality will be implemented and tested in a later development phase.
