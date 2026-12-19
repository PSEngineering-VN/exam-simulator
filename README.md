# Exam Simulator

Browser-based certification exam test simulator. Load a QuizBank JSON (and
optional exhibit images) via the file picker to take a practice test or
study mode run. Nothing is uploaded — everything runs client-side.

QuizBank JSON files are produced by the `exam-toolkit` pipeline
(`PSEngineering-VN` private repo, not public).

## Local dev

Open `index.html` directly, or serve it:

```bash
python -m http.server 5173
```

## Deployment

Static site, served by nginx (see `Dockerfile`). Deployed as a service in
`ps-tools-frontend`'s `docker-compose.yml` on the lab server.
