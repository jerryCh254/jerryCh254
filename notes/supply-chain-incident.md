# A supply chain attack in two of my repositories

**Date:** 19 December 2026

**Result:** contained and cleaned the same day. No secrets were exposed.

## Summary

Two of my personal repositories were poisoned by PolinRider, a malware campaign that security researchers link to North Korea. The changes came from the account of a collaborator whose laptop was infected. For about four weeks that account rewrote the latest commit on every branch and kept the original author and date, so the history looked completely normal.

I found it, removed the access, cleaned every branch and every deployment, and checked my own machine. This note explains how.

## How I noticed

Vercel sent me emails about failed preview builds on three branches that I never deploy. A failed build on a branch nobody works on is not a normal event, so I opened the latest commits on those branches and compared them with what I expected to see.

## What the attacker changed

Every branch had one rewritten commit. Each of those commits did the same five things.

1. It added a file called `init` in the root of the project, about 17 KB of obfuscated JavaScript.
2. It hid a loader inside the build config. The line looks normal in an editor, but after a long run of spaces it continues with obfuscated code that starts with `global.i = 'A10-*1049'` and a base91 decoder.
3. It put `node init &&` in front of the `dev`, `build` and `start` scripts in `package.json`, so the payload runs the moment anyone starts the app.
4. It added a `.vscode` folder with a task that runs when the folder is opened, which is a second way in for anyone using VS Code or Cursor.
5. It edited `.gitignore` so that `.env` files were no longer ignored, which makes the next stolen secret easier to commit.

## What I did, in order

1. **Removed the access.** I removed the collaborators from both repositories. Then I checked for deploy keys, webhooks and any other repository they could reach. There were none.
2. **Cleaned without cloning.** I did not pull the poisoned branches onto my laptop. I read the files through the GitHub API, wrote clean versions, and committed them through the Git Data API as one ordinary commit per branch. Six branches were cleaned this way.
3. **Did not force push.** I chose not to rewrite history. A force push from my side would have destroyed the evidence and broken everyone else's clones. The old commits are still in the history, and they are documented here.
4. **Scanned again.** I checked every branch again for every sign listed below. Nothing was left.
5. **Cleaned the deployments.** I deleted 39 Vercel deployments that had been built from poisoned commits. Production now runs only the clean commits.
6. **Checked my own laptop.** I looked for the known traces of this campaign on my machine and found none.

## What could have been taken

The Vercel projects held no environment variables, so the preview builds had no secrets to give away. My own laptop showed none of the known traces. The collaborator's laptop is the real victim. It needs to be rebuilt, and every password changed from a clean device, before that access comes back.

## What I would tell another team

1. **Protect every shared branch against force pushes.** With that rule in place, this attack would have been blocked at the very first push.
2. **Treat a preview build as running untrusted code.** Keep real secrets out of preview environments.
3. **Read the scripts before you run them.** Look at `package.json` scripts and editor task files in any project that comes from someone else.
4. **Take small odd signals seriously.** A few failed builds on unused branches were the only clue.
5. **Remove access first, then clean.** Give access back only when the machine has been rebuilt.

## Signs to look for

In a repository:

```sh
# A file called init in the project root
ls -la init

# node init added to the npm scripts
grep -n "node init" package.json

# Code hidden after a long run of spaces in config files
grep -nE " {200,}[^ ]" *.config.js *.config.mjs

# An editor task that runs when the folder is opened
grep -rn "folderOpen" .vscode
```

On a developer machine:

```sh
# Folders this campaign is known to leave behind in the home folder
ls -la ~/.node_modules ~/.npl ~/.n2 ~/.n3 2>/dev/null
```

## Further reading

1. [OpenSourceMalware: PolinRider, DPRK compromised hundreds of GitHub repositories](https://opensourcemalware.com/blog/polinrider-dprk-compromised-hundreds-of-github-repos)
2. [SecurityWeek: North Korean hackers target open source developers in supply chain attacks](https://www.securityweek.com/north-korean-hackers-target-open-source-developers-in-supply-chain-attacks/)
