# Gowdham K — Portfolio

Requires Node.js 22 and npm. Run `npm install`, `npm run dev`, then `npm run build` and `npm run preview` to check production output. Edit `src/data.ts` for projects, skills and services. Screenshots are in `public/images`; account/project labels were masked. Replace `public/resume.pdf` when your resume changes. The contact buttons use email and social links, not a backend form.

## Deploy to existing GitHub repository safely
Clone https://github.com/Gowdhamrenu/portfolio.git into a separate folder. Create a branch with `git switch -c portfolio-v2`. Copy all files from this ZIP into that clone (including `.github` and `.gitignore`, excluding `.git`). Run npm install and npm run build. Commit the generated package-lock.json too. `git add .`, `git commit -m "Rebuild professional portfolio"`, `git push -u origin portfolio-v2`. Open a pull request into main and review before merging. In repository Settings > Pages select GitHub Actions as Source. Merge the PR, then check Actions for successful deployment. Expected URL: https://gowdhamrenu.github.io/portfolio/. For a different repository, change the Vite base path. For Netlify or Vercel root hosting change base to '/'.

No proprietary source code or full company deck is included. Confirm screenshot redactions and public resume details before publishing. Project-specific metrics are intentionally not invented. The 1,000+ learners figure applies across HHC apps. No live demo is claimed for CollabBoard.
