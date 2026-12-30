<p align="center">
  <a href="https://tekitup.net">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
      <img src="docs/logo-light.png" alt="TekitUp" width="240">
    </picture>
  </a>
</p>

<p align="center">
  <b>tekitup.net, the website of the TekitUp association.</b><br>
  Three plain HTML pages in French, one stylesheet, no script and no build.
</p>

<p align="center">
  <img alt="HTML" src="https://img.shields.io/badge/HTML-plain-E34F26">
  <img alt="No script" src="https://img.shields.io/badge/JavaScript-none-2EA44F">
  <img alt="NixOS" src="https://img.shields.io/badge/deployed%20with-NixOS-5277C3">
</p>

<p align="center">
  <a href="#the-pages">The pages</a> ·
  <a href="#changing-a-page">Changing a page</a> ·
  <a href="#deploying">Deploying</a> ·
  <a href="https://tekitup.net">tekitup.net</a>
</p>

## The pages

| File | Page |
|---|---|
| `site/index.html` | <https://tekitup.net> |
| `site/mentions-legales.html` | the legal notice |
| `site/statuts.html` | the statutes of the association |
| `site/assets/` | the stylesheet, the font (Figtree, its licence next to it) and the pictures |
| `docs/` | the logo for a light and for a dark page, which the READMEs of our repositories show. Not served |

## Changing a page

Only `site/` is served. To look at a change, open `site/index.html` in a browser.

## Deploying

`web-fr-mlh1` serves one commit of this repository. Its number and its hash are in
`nixos-configurations/web-fr-mlh1/source.nix` of [`tiu-nix-config`](https://github.com/tekitup-net/tiu-nix-config),
where a test also checks that every file that the first page names is served. After a push here, put the new
commit and its hash there: the push of `tiu-nix-config` is what deploys.
