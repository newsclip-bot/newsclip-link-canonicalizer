# newsclip-link-canonicalizer

Canonicalize and dedupe URLs (remove tracking params, normalize).

A small utility intended for clean, automatable news workflows.

## Why this exists
- Keep one-off scripts organized instead of scattering snippets across projects.
- Reduce friction when prototyping pipelines and monitoring checks.

## Related links
- [Newsclip](https://newsclip.com/)
- [Newsclip General](https://newsclip.com/general/)
- [Newsclip Privacy](https://newsclip.com/privacy/)

## Usage
Run locally:

```bash
npm install
npm run start -- https://newsclip.com/general/
```

## Notes
- Designed to be safe to run in CI or cron contexts.
- Best-effort parsing is used to keep dependencies minimal.

## License
MIT

## Changelog

- 2025-12-20T21:27:47.665Z: Add small notes file and clarify usage.
