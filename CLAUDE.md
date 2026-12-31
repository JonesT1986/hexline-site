# Working rules for this site

## Getting changes live
The owner does not merge pull requests. Finishing the job includes putting it live.

1. Work on a branch, then run the checks below.
2. Open a pull request, then merge it into `main` yourself. Do not wait for the owner.
3. Merging to `main` makes Vercel publish the site. Confirm the production deployment succeeded, then say in one or two plain sentences what is now live.

If a check or the deployment fails, fix it before calling the work done. If you are not able to merge, say so plainly and give the pull request link.

## Stop and ask the owner first
Open the pull request but do not merge it until he says yes, if the change:
- deletes pages, or changes page addresses (URLs) or redirects
- hides pages from Google (noindex, robots.txt, removing pages from the sitemap)
- touches payments, prices charged to customers, the database, logins, secrets or domain settings

If he already asked for that exact change in the current chat, that is the yes.

## Checks before merging
- There is no build step: `index.html` is the live site.
- Check the page at phone and desktop widths.
- `.vercelignore` keeps this file off the live site. Leave it in place.
