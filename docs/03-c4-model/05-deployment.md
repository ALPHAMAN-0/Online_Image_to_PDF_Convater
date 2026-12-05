# C4 Deployment: build and publish, GitHub Pages and the user's device

This supplementary diagram shows where the app is built, where the built files are published and where they run. It is drawn from `.github/workflows/deploy.yml` and the README. The local development setup is not drawn.

```mermaid
flowchart TB
    subgraph gh ["GitHub [Deployment node: source host]"]
        repo["<b>Repository</b><br/>[Container: git, branch main]<br/>Source code and docs"]
    end
    subgraph runner ["GitHub Actions runner ubuntu-latest [Deployment node: build machine]"]
        build["<b>Build job</b><br/>[Container: npm ci and next build, Node 20]<br/>Writes the out folder"]
        deployJob["<b>Deploy job</b><br/>[Container: actions/deploy-pages]<br/>Publishes the Pages artifact"]
    end
    subgraph pages ["GitHub Pages [Deployment node: static hosting]"]
        site["<b>Static site</b><br/>[Container: static files]<br/>Served over HTTPS at /repository-name/"]
    end
    subgraph device ["End user's device [Deployment node: desktop or phone]"]
        browser["<b>Web App</b><br/>[Container: static files in the browser]<br/>Runs all conversion locally"]
    end

    repo -->|"Starts the workflow on push to main or a manual run<br/>[GitHub webhook]"| build
    build -->|"Uploads the out folder as the Pages artifact<br/>[GitHub Actions artifact]"| deployJob
    deployJob -->|"Deploys the artifact to the site<br/>[OIDC id-token]"| site
    site -->|"Serves the HTML, JavaScript and CSS<br/>[HTTPS]"| browser

    style gh fill:none,stroke:#444444
    style runner fill:none,stroke:#444444
    style pages fill:none,stroke:#444444
    style device fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Repository | Container | git, branch `main` | Holds the code and docs |
| Build job | Container | GitHub Actions, Node 20, `npm ci`, `npm run build` | Builds the static export. `NEXT_PUBLIC_BASE_PATH` is set to `/<repository name>`. |
| Deploy job | Container | `actions/deploy-pages` | Publishes the artifact. Uses the `id-token` permission. No stored secret is needed. |
| Static site | Container | GitHub Pages | Serves the files. The sub-path is the repository name. |
| Web App | Container | Static files in the browser | Runs the converter on the user's device |

Vercel is an optional host. The README says it can import the repository and build without the base path. It is not drawn here, because the repository's deploy path is GitHub Pages. See [01-system-context.md](01-system-context.md).

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Repository | Build job | Push to `main` or manual run starts the workflow | GitHub webhook |
| Build job | Deploy job | Uploads the `out` folder | GitHub Actions artifact |
| Deploy job | Static site | Publishes the site | OIDC, `actions/deploy-pages` |
| Static site | Web App | Delivers the files to the browser | HTTPS |

Runs are queued, not cancelled (`concurrency: group pages`, `cancel-in-progress: false`).

**Evidence:** `.github/workflows/deploy.yml`, `next.config.mjs`, `README.md` (Deploying to GitHub Pages).
