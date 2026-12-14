# Deploy rules for this site

Read this before changing anything in this repo.

This site is hosted on Netlify on a credit plan. Every deploy to the live branch costs 15 credits from one monthly allowance shared by all of Anastasia's sites. Deploy Previews and branch deploys are free, and so are failed deploys. On the Free plan, running out of credits pauses every site, client sites included.

- Live branch: `main` (anything that lands here goes live at https://handsoff.works)
- Netlify project: `handsoff-works`

## How to make a change: preview first, go live once

1. Never commit straight to `main`. Create a working branch and open a pull request into `main`:
   `gh api repos/FrugalSolopreneur/handsoff.works/pulls -f title='...' -f head='<branch>' -f base='main' -f body='...'`
2. Netlify builds a free preview at `https://deploy-preview-<PR number>--handsoff-works.netlify.app`. Send Anastasia that link; she reviews on her phone.
3. Keep adding commits to the same pull request until she approves. Everything from one session goes in one pull request, not one deploy per tweak.
4. Pushing a working branch and opening a pull request is free and fine. Merging into `main` needs Anastasia's explicit go-ahead. Squash-merge so the change goes live as one deploy:
   `gh api -X PUT repos/FrugalSolopreneur/handsoff.works/pulls/<n>/merge -f merge_method=squash`

## Commits that change nothing visitors see

Working files (this `.claude/` folder, README, brand templates, editable sources) do not need a deploy. Put `[skip netlify]` in the commit message and Netlify will not build it. Better still, keep editable sources and other working files in Anastasia's Google Drive rather than in this repo.

## Automated deploys

Anything automated that commits here (for example an n8n workflow) costs 15 credits per run. Agree the schedule with Anastasia before adding one, and batch to weekly at most unless she says otherwise.

## Specific to this site

- The `/support`, `/privacy-policy` and `/terms-of-service` addresses are the support and policy URLs registered in Stripe. Never rename or move them.
- Public contact is hello@handsoff.works. Never add Anastasia's phone number anywhere on the site.
- Before this repo existed, the site was uploaded to Netlify by hand. Do not go back to drag-and-drop uploads: each one is a full production deploy with no preview.
