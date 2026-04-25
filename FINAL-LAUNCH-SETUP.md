# Final Launch Setup Report

## Status

The site is ready for GitHub connected Cloudflare Pages deployment.

## Final URL structure

Pages:

- /
- /apply/
- /eligibility/
- /providers/
- /documents/
- /lifeline/
- /about/
- /contact/
- /editorial-policy/
- /privacy-policy/
- /terms/

Posts:

- /government-tablet/
- /ebt-tablet/
- /medicaid-tablet/
- /phone-tablet-bundle/
- /lifeline-tablet/
- /low-income-tablet/
- /food-stamps-tablet/
- /airtalk-tablet/
- /qlink-tablet/
- /assurance-tablet/
- /standup-tablet/
- /truconnect-tablet/
- /safelink-tablet/
- /tablet-documents/
- /acp-tablet-update/

## Counts

- Final pages: 11 including homepage
- Final posts: 15
- Sitemap URLs: 26
- Image manifest entries: 31
- Final image files included: 31

## Image folders

- assets/images/final/home/
- assets/images/final/posts/
- assets/images/final/infographics/

## Cloudflare Pages settings

- Framework preset: None
- Build command: leave blank. If Cloudflare forces a command, use npm run build
- Build output directory: .
- Root directory: blank
- Production branch: main
- Custom domain: freetabletbenefit.com

## QA result

Run before upload:

```bash
npm run build
```

The build script verifies deploy root and runs the SEO QA script.

## Remaining manual tasks

- Push this project to GitHub main.
- Connect the GitHub repo to Cloudflare Pages.
- Use build output directory `.`.
- Add custom domain freetabletbenefit.com after the pages.dev URL works.
