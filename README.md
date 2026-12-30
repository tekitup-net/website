# tekitup.net

The website of the TekitUp association: three plain HTML pages in French, one stylesheet, no script and no build.

| File | Page |
| --- | --- |
| `site/index.html` | <https://tekitup.net> |
| `site/mentions-legales.html` | the legal notice |
| `site/statuts.html` | the statutes of the association |
| `site/assets/` | the stylesheet, the font (Figtree, its licence next to it) and the pictures |

Only `site/` is served. To look at a change, open `site/index.html` in a browser.

## Deploying

`web-fr-mlh1` serves one commit of this repository. Its number and its hash are in
`nixos-configurations/web-fr-mlh1/source.nix` of `tiu-nix-config`, where a test also checks that every file
that the first page names is served. After a push here, put the new commit and its hash there: the push of
`tiu-nix-config` is what deploys.
