# Scrolless Typo Redirect

This repository handles redirects from the typo domain `scrolless.ch` to the main site `scrollless.ch` with a tracking parameter.

## Purpose

When users misspell "scrollless" as "scrolless", they are automatically redirected to the correct domain with `?ref=typo` parameter for analytics tracking.

## Setup

1. DNS A records for `scrolless.ch` point to GitHub Pages IPs:
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153

2. GitHub Pages custom domain set to: `scrolless.ch`

3. Redirect target: `https://scrollless.ch?ref=typo`