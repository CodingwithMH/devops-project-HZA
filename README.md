# devops-project-HZA

Team: HZA

## Members
| Name | Roll number | GitHub |
|---|---|---|
| Muhammad Hammad | 23-NTU-CS-FL-1222 | CodingwithMH |
| Zainab Sajid | 23-NTU-CS-FL-1218 | z23txr |
| Ahad Abrar | 23-NTU-CS-FL-1127 | ahadabrar |

## Review turnaround
Every pull request gets a review within **1 working day**.
## devops-pipeline package

Renders Markdown sources into HTML pages.

Usage: `npx devops-build <source.md> <dest.html>`

Changelog: 1.1.1 updates this README.

## Run in Docker

```bash
docker build -t devops-site:1.2.0 .
docker run -d --name site -p 8080:3000 -e APP_ENV=docker devops-site:1.2.0
curl -s localhost:8080/health
docker stop site && docker rm site
```

The image is small (Alpine, `npm ci --omit=dev`), cache-friendly (package files copied first)
and runs as the non-root `node` user. Config comes from the environment (`PORT`, `APP_ENV`).
