# aachum — threat intelligence & malware research

Hugo + PaperMod site, deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `v4`.

- New report: `hugo new research/<slug>.md`, then fill `reportType`, `tlp`, `keyFindings` and `downloads` in the front matter.
- Drafts (`draft: true`) are not published. Preview them with `hugo server -D`.
- IOC files go in `static/iocs/<report>/`, images in `static/images/<report>/`.
- Custom domain: add `static/CNAME` with the domain and set it in the repo's Pages settings.
