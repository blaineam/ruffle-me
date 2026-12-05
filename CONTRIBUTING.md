# Contributing to ruffle-me

Thanks for being here. ruffle-me is a one-page site that plays Flash (.swf) files in the browser using the Ruffle emulator, installable as a web app.

Small fixes, bug reports, and good questions are all welcome. You do not need to
ask permission to fix a typo or a clear bug.

## Before you start

- For anything bigger than a small fix (a new feature, a behavior change, a big
  refactor), please **open an issue first** so we can agree on the shape before
  you spend your time.
- Look through existing issues and pull requests in case someone is already on it.
- Be kind. This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- Found a security problem? Please do not open a public issue. Follow
  [SECURITY.md](SECURITY.md) instead.

## Building and testing

There is no build step. Run it the way the real site runs:

```bash
docker compose up -d
```

then open `http://localhost:8420`. You can also serve the folder with any static file server. Please test dropping a `.swf` in, the CRT toggle, Reset, and (if you touch `sw.js` or `manifest.json`) installing and reloading offline.

## Code style

Plain HTML, CSS and JavaScript in `index.html`; no frameworks or build tooling. Keep it light and keep the neon look consistent. Files a user drops never leave their device, and I want to keep it that way. The pinned Ruffle version is bumped by a weekly workflow, so please do not bump it by hand.

## Sending a pull request

1. Fork the repository and make a branch from `main`.
2. Keep the change focused. One idea per pull request is much easier to review.
3. Run the checks above and say in the description what you ran.
4. Describe what changed and why, and link the issue if there is one.

I read every pull request. I may ask for changes, and I may sometimes say no to
something that is good but does not fit; I will always tell you why.

## License of your contributions

ruffle-me is released under the terms in [LICENSE](LICENSE). By opening a pull request you
agree that your contribution is licensed under those same terms. There is no CLA
and no sign-off requirement.

## Reporting bugs

Open an issue and include:

- what you expected, and what happened instead
- the smallest steps that reproduce it
- version or commit, and your OS
- the browser and device
- the kind of .swf (and a small sample if you can share one)

Thank you for helping make ruffle-me better.
