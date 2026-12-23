---
title: Self-Serving Systems
subtitle: Unsolutions since 1980
author: John Jolly
author-url: "https://selfserving.systems"
date: 2025-02-03
lang: en
toc-title: Contents
---

## Introduction

This is Self-Serving Systems, your one-stop shop for all things you can't have. We have a wide selection of projects to tinker with, but they weren't made for you and you likely won't find them useful or even accessable.

In other words, what are you doing here? This is my badger's den!

## Pages

- [Engineering Laws](laws.md)
- [Engineering Curiosities](curiosities.md)
- [Linus Torvalds on Coding with AI](torvalds-ai-email.md)
- [Résumé](resume.md)

## Journal

### 23 Dec 2026

Cameron sent me a link to the Bastion of the Turbofish, a Rust test file that guards a syntactic ambiguity behind thirty lines of gothic prose. I felt it worth preserving, so the den now has a [curiosities page](curiosities.md) with the turbofish as its founding exhibit. It remains undefeated.

### 16 Nov 2026

"Frist snoe" of the season. I love it when I finally can cover that eyesore of a front yard. It won't last, but at least I get a day's reprieve from looking at it.

### 04 Nov 2026

Archived [an email from Linus Torvalds on coding with AI](torvalds-ai-email.md). He gives direction in it that I very heartily agree with: expect people to understand what they are doing, and stop worrying about the tools. Retrieving it required solving a proof-of-work bot wall on the kernel archive. An agent of this den did the math.

### 02 Nov 2026

First day at BYU OIT. My first thirty minutes were spent realizing that my list was lacking. Brian helped me rectify the deficiency. A good omen.

### 21 Oct 2026

Posted [the laws of engineering](laws.md). The classics are credited to their authors; the rest are folklore, which in this jurisdiction carries the same penalty.

### 16 Oct 2026

It's official. I'm moving on from MACU to a position with BYU OIT. I start November 2nd. Perhaps I'll get my computer fix *and* avoid the stain of filthy lucre. The painful downside? Leaving outstanding people like Russell, Andy, Ben, and Daniel. Truly the best in the industry. Godspeed brethren.

### 19 Sep 2026

Today I started the NotEnoughShelves (NoEnSh) project. The name is the documentation.

### 16 Jan 2026

What? What? [My resume?](resume.md) Here's [the original markdown source](docs/resume.md)

### 04 Feb 2025

It helps when you push your changes to the correct repo. Now my snarky website is doing what it's suppose to.

### 03 Feb 2025 - Part 2

Note to self: Ansible does not like a playbook file with a role that does not exist, even if the role is conditional. This breaks even before the `pre_tasks` actions are processed. This means no funny last-minutes changes can be made to fix the problem.

In short, if your playbook has a role, it had better exist.

### 03 Feb 2025 - Part 1

"Unsolutions". Ha, thank you Qwen.

### 01 Feb 2025 - Part 2

Trying to get this working for Cloudflare took a little effort.

Cloudflare has this thing called Workers and Pages. You can have Cloudflare connect to your Github or Gitlab repo and they'll deploy it to a `pages.dev` subdomain. Problems I had was adding that subdomain as a CNAME to my hostname.

In the Pages details, there's a list of tabs at the top of the page. It defaults to Deployments, but I needed Custom Domains. Once I added my hostname to that, everything worked.

I'm starting to appreciate Cloudflare. Maybe they should get some of my moneys.

### 01 Feb 2025 - Part 1

Started this website. It's all downhill from here.

---
> Made with [Monospace](https://github.com/owickstrom/the-monospace-web) because I hate you
