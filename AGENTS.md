# AGENTS.md: rules for runpod-llama-server

Docker image for RunPod that serves GGUF models with llama.cpp. `README.md`
has the settings and the list of files.

## Rules

- One tag per model: `models/<tag>.env`, plus `<tag>` in the matrix of
  `.github/workflows/build.yml` and in the table of the README. No `latest` tag.
- Keep the `server-cuda12` base image; the README says why.
- `START_ARGS` lives only in `models/<tag>.env`; the README points to it.
- No API key or token in the image, the `.env` files or the logs. They come
  from the RunPod template.
- A push to `main` that changes the image files builds and publishes the image,
  then deletes the older ones.

## Branches, commits and pull requests

- Branches: `type/topic`, with the types of the commits, in lower case with
  hyphens, e.g. `feat/qwen4-tag`. `main` is the only branch that stays.
- Commits: conventional commits with a scope, e.g.
  `feat(models): add the qwen4 tag`. No attribution lines.
- Pull request titles: written the same way as commits.
- Never push without being asked.
