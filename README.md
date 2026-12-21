# Branded Media Studio (BMS)

Your own gazette and podcast, built only from the sources you bring, with every sentence traceable to its source.

This repo holds the BMS landing page: https://buildwizai.com/ (served from GitHub Pages at https://buildwizai.github.io/bms/ through a Cloudflare Worker)

BMS runs the same editorial workflow as [The AI Gazette](https://luongnv.com/news/) and the [Build Wiz AI podcast shows](https://luongnv.com/podcast/ai/): ingest → verify against sources → write → render → voice. One checked script becomes a written edition and a podcast episode. BMS is in hands-on pilots, with export-only output.

Founder: Luong Nguyen ([LinkedIn](https://linkedin.com/in/luongnv89), [X](https://x.com/luongnv89)). Pilot requests: bms@buildwizai.com.

## Site

- Plain static site in `website/`, no build step.
- Every push to `main` deploys it with GitHub Actions (`.github/workflows/pages.yml`).
- Asset paths are relative, so the page works both at `/bms/` and on a custom domain.

Local preview:

```bash
python3 -m http.server 8000 -d website
```

## License

MIT, see [LICENSE](LICENSE).
