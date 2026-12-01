# Hermes Agent — public info site (user-site root)

Static GitHub Pages site served at the account root, providing the public-facing **application home page**
and **privacy policy** required for Google Cloud OAuth consent screen branding/verification.

- Home page: <https://allegedly-dev.github.io/>
- Privacy policy: <https://allegedly-dev.github.io/privacy.html>
- Google verification file: <https://allegedly-dev.github.io/google8e085244c5051462.html>

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | Application home page — what the app is, which Google scopes it uses and why |
| `privacy.html` | Privacy policy — data accessed, storage, use, sharing, retention, deletion, contact |
| `google8e085244c5051462.html` | Google site-verification file for the `allegedly-dev.github.io` property |
| `.nojekyll` | Serve files directly (no Jekyll build step) |

## Why the repo is named `allegedly-dev.github.io`

GitHub Pages serves a repository named `<account>.github.io` at `https://<account>.github.io/` — the account
root. Any other repository name is served at `https://<account>.github.io/<repo>/` instead, which is why the
home page and privacy policy live here and not in `hermes-agent-info`.

## Context

Hermes Agent is a single-user, self-hosted personal AI assistant. It runs on the operator's own machine and
connects to the operator's own Google account. This repository exists only to host the public documents Google
requires; it contains no application code.
