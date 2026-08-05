# Lys Games — Legal

Public hosting for the legal documents Google Play requires to be reachable at a stable,
publicly accessible URL.

This repository is **public on purpose**. Google Play requires the privacy policy URL to be
openly reachable (no login, no geofencing, not a PDF), so it cannot live in a private repo —
GitHub Pages does not serve private repositories on the free plan either way.

## Published pages

| Page | URL |
|---|---|
| Index | https://lysandergg.github.io/lysgames-legal/ |
| Jungly privacy policy | https://lysandergg.github.io/lysgames-legal/jungly/ |

## Play Console

The Jungly URL goes in **Play Console → Policy → App content → Privacy policy**, and its
contents must stay consistent with the **Data safety** declarations. Google cross-checks the
two, and a mismatch between them is one of the most common causes of review rejection. If the
Data safety answers change, update the policy in the same pass.

## Editing

Plain static HTML, no build step and no dependencies. Edit the file, commit, push — GitHub
Pages redeploys automatically within a minute or so.

The canonical source text for the Jungly policy also lives with the game project at
`_recovery/privacy-policy.md` in the (private) `Jungly-Reconstructed` repository. Keep the two
in step if you change one.
