---
name: crm-and-link-rotator
description: "CRM and the short-link rotator: monitoring, the Cloudflare rotator, and the combined product."
---

# CRM And Link Rotator

Consolidated skill 12 of 42 — The Passive CEO stack. Contains 3 original Hub skills, each preserved below as a named section, verbatim.

## Skill CRM: CRM Monitoring

Weekly CRM monitoring (Wednesdays 3 PM Detroit): checks the PythonAnywhere CRM (site up, pipeline counts, signups, referrals) against the Systeme.io contacts list, flags drift, removes verified do-not-contact contacts from both systems, evidence logged, and monitors bounces (report only, never deletes). Reports one status per run to Alfred with a Hub-review receipt; gaps reported honestly.

## Skill 18A: Build Your Own Link Rotator (Cloudflare)

Build a hijack-proof short-link rotator on your own Cloudflare account: Worker for 302 redirects, Workers KV for the link store, D1 for click counts, your own subdomain via Custom Domain, and a Pages dashboard for create/swap/weights/simulator. Links live in your account, on your domain — nobody can repoint them but you.

## Skill 18: CRM + Short-Link Rotator

The CRM rotator setup prompt — Cloudflare-free; the Cloudflare step lives only in the CRM rotator product (course 717118, Module 12). One Flask app on PythonAnywhere free (CRM + short-link rotator), two routes — TPM Rotator as the quick start, the combined app as the free path — plus the Namecheap signup for your own domain: free subdomain, no cost, or $10/mo Developer + a domain from Namecheap.
