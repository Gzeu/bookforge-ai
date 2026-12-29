# Note de release — Gzeu/bookforge-ai

Bump sugerat din mesajele de commit: **minor** (major = schimbări incompatibile, minor = funcționalități noi, patch = corecții).
Tag sugerat: verifică local cu `git tag --sort=-v:refname | head -5` și alege următoarea versiune; dacă e primul release, începe cu v1.0.0.

## ✨ Funcționalități noi
- add Humor & Satire genre — completes the 20-genre library
- Cerebras-first niche research + generate premise via Cerebras on index
- Cerebras title generator + redesigned UI with title voting flow
- add Mistral and Cerebras as free AI providers — .env.example, niche_research, web/app.py, generate_book

## 🐛 Corecții
- deterministic categories test + CI installs dev extras
- pin ruff lint rule set explicitly — CI lint was never green
- repair broken test collection and failing tests — CI green again
- update Cerebras model to llama-3.3-70b (llama-4-scout deprecated)
- replace Jinja2Templates with direct Environment(cache_size=0) — Python 3.14 LRUCache tuple-key bug
- pyproject.toml build-backend setuptools>=75 + hatchling fallback, Python 3.10-3.14 compat
- v1.5.2 — libasound2t64 Dockerfile, requirements.txt sync pyproject, .gitignore extins
- v1.5.1 — import re top-level, kdp_upload FileNotFoundError, niche_research timeout=30, web version 1.5.0

## 📚 Documentație
- README complet v1.5.0 — arhitectura, toate rutele API, cover presets, email, Docker

## 🔧 Altele
- update .github/RELEASES.md with v1.5.1 and v1.5.2 SHAs
- add .github/release-tags.md for v1.4.0, v1.4.1, v1.5.0 reference

