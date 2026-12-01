# Hermes Agent — public info site

Static GitHub Pages site providing the public-facing **application home page** and **privacy policy**
required for Google Cloud OAuth consent screen branding/verification.

- Home page: <https://allegedly-dev.github.io/hermes-agent-info/>
- Privacy policy: <https://allegedly-dev.github.io/hermes-agent-info/privacy.html>

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | Application home page — what the app is, which Google scopes it uses and why |
| `privacy.html` | Privacy policy — data accessed, storage, use, sharing, retention, deletion, contact |
| `.nojekyll` | Serve files directly (no Jekyll build step) |

## Context

Hermes Agent is a single-user, self-hosted personal AI assistant. It runs on the operator's own machine and
connects to the operator's own Google account. This repository exists only to host the two public documents
Google requires; it contains no application code.
