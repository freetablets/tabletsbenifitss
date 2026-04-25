# Cloudflare Pages Deployment

This project is a static HTML, CSS, and JavaScript site. It is ready for Cloudflare Pages through GitHub.

## Recommended Cloudflare Pages settings

Use these exact settings when connecting the GitHub repository:

- Framework preset: None
- Build command: leave blank. If Cloudflare forces a command, use npm run build
- Build output directory: .
- Root directory: leave blank
- Production branch: main
- Project name: tabletsbenifits, or any Pages project name you choose

The production preview URL will look like:

- https://tabletsbenifits.pages.dev/

The final custom domain should be:

- https://freetabletbenefit.com/
- https://www.freetabletbenefit.com/ if you want the www version too

## Steps

1. Upload this whole project to a GitHub repository.
2. Open Cloudflare dashboard.
3. Go to Workers and Pages.
4. Create a Pages project.
5. Choose Connect to Git.
6. Select the repository.
7. Use the settings above.
8. Deploy.
9. First test the pages.dev URL.
10. After the pages.dev URL works, add the custom domain freetabletbenefit.com.

## Important

Do not use Direct Upload for this project. Use GitHub connected deployment.

Do not set the build output directory to `/`. Use `.` because index.html is in the repository root.

## If pages.dev shows 404

Check these items:

- Production branch is main.
- Build command is npm run build.
- Build output directory is `.`.
- Root directory is blank.
- index.html exists in the repository root.
- The latest Cloudflare deployment finished successfully.
- You are opening the production URL, not an old preview URL.

## Images

Final images are already included under:

- assets/images/final/home/
- assets/images/final/posts/
- assets/images/final/infographics/

If you replace images later, keep the same filenames and push to GitHub. Cloudflare Pages will redeploy automatically.
