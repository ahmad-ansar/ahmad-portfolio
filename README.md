# Ahmad Ansar's Portfolio

The source for [ahmadansar.com](https://ahmadansar.com). I'm a cybersecurity
student at Wentworth, and I built this site to show my lab work and to have
something real to lock down and talk about.

It's plain HTML, CSS, and JavaScript. No framework, no build step.
Cloudflare Pages deploys it straight from `main`.

## What's on it

Projects, experience, education, and a small password strength estimator.
The estimator runs entirely in your browser. Nothing you type is sent,
stored, or logged.

## Security choices

- `_headers` sets a Content Security Policy, clickjacking protection, a
  referrer policy, and a permissions policy.
- No external fonts, trackers, ads, or contact form. Fewer third parties
  means fewer things that can go wrong.
- The résumé on the site is a public version. It has no phone number or
  home address.
- Security contact info is in
  [`/.well-known/security.txt`](https://ahmadansar.com/.well-known/security.txt).

## Run it locally

Open `index.html` in a browser, or run `python3 -m http.server` in the
repo folder and go to `localhost:8000`.
