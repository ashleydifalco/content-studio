# 🎬 Cinematic Content Studio

Jose Oliveira-style social media content generator.
Deployed on Vercel with an Anthropic API proxy.

## Project structure

```
content-studio-vercel/
  api/
    claude.js       ← serverless function (Anthropic proxy)
  public/
    index.html      ← the Content Studio tool
  vercel.json       ← routing config
  .gitignore        ← keeps your API key off GitHub
```

## Environment variable required

In your Vercel project settings, add:

| Name | Value |
|------|-------|
| `ANTHROPIC_API_KEY` | `sk-ant-...your key...` |

Get your key at: https://console.anthropic.com/keys
