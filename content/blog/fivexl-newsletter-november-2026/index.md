---
title: 'FivexL Newsletter, November 2026'
author_id: FivexL
date: 2026-12-10
description: 'FivexL Newsletter for November 2026 - Latest updates, blog posts, and insights from our cloud engineering team.'
author: FivexL
author_link: https://fivexl.io/
category: Newsletter
panel_image: fivexl-newsletter-white-logo.png
tags: ['Newsletter', 'AWS', 'Cloud Engineering']
---

## Intro

Greetings!

We published our first free guide this month. The [FivexL Container Hardening Guide](https://fivexl.io/resources/container-security/container-hardening-guide/) is 88 pages on how we build and run hardened container images on AWS, the same practices we use on client work.

FivexL is also now a Certified Services Partner in the Claude Partner Network. And if you missed our live Amazon Bedrock AgentCore session with AWS, the recording is out.

On the open-source side, CloudTrail to Slack 5.0.0 now ships as a pre-built Lambda container image, and Account Baseline moves to version 6 of the IAM module. You'll also find five new DevSecOps Talks episodes, covering hacked fridges, rebuilding SaaS tools in-house, and what slows teams down once AI writes the code.

<!--more-->

## Free guide: FivexL Container Hardening Guide

<a href="https://fivexl.io/resources/container-security/container-hardening-guide/"><img src="/resources/container-security/container-hardening-guide/card.png" alt="FivexL Container Hardening Guide" style="max-width: 500px;" /></a>

A container image usually ships with more than the application needs: a shell, a package manager, `curl`. Each of those makes an attacker's next step easier once they're inside. The guide shows how we remove them and what we put in their place, from the base image to the running task.

Across 27 practices, with examples for Amazon ECS and Kubernetes, you'll learn how to:

- Start from a minimal base image, with no shell, no package manager and no download tools.
- Keep build secrets out of the image, and use OIDC instead of static keys in CI.
- Scan every image before it merges or ships.
- Attach an SBOM and provenance, and sign the image.
- Run with a read-only root filesystem.

It's for engineers who build container images, teams running containers on ECS or EKS, and platform teams that own CI and base images. We review it every quarter.

{{< button_cta url="/resources/container-security/container-hardening-guide/" text="Download the free guide" >}}

## Events

### Webinar recording: Amazon Bedrock AgentCore

On 11 November, [Vladimir Samoylov](https://fivexl.io/specialist/vladimir-samoylov/) (Partner and Principal Consultant, FivexL) and Jyri Seiger (Senior Solutions Architect for Startups, AWS) ran a live webinar on how to run an AI agent proof-of-concept on AWS without exposing your production environment, your customer data or your existing auth layer.

They walked through Amazon Bedrock AgentCore end to end, from the runtime, including the sub-two-second cold starts in Runtime v2 regardless of image size, to the Firecracker microVMs that isolate every session.

[Watch the full recording](https://www.youtube.com/watch?v=APpN-wAf1_0)

If you only have a minute, three short clips cover [the parts of AgentCore people miss](https://www.youtube.com/shorts/N68hqXeEW9o), [how AgentCore isolates every AI session](https://www.youtube.com/shorts/Yxr3GI9iT5w) and [AgentCore Runtime v2](https://www.youtube.com/shorts/Ia5ckDF7P0c).

Once a proof-of-concept works, the next question is how to run it in production. Our [Amazon Bedrock in Production](https://fivexl.io/ai-to-production/) service covers that step, with multi-tenancy, guardrails, cost controls and observability built in. If you're planning an agent PoC of your own, [book a consultation](https://fivexl.io/contact/) and we'll look at your setup with you.

## Updates

### Claude Certified Services Partner

FivexL is now a Certified Services Partner in the Claude Partner Network.

Our team has the certifications to back it. [Vladimir Samoylov](https://fivexl.io/specialist/vladimir-samoylov/), [Fernando Goncalves](https://fivexl.io/specialist/fernando-goncalves/), [Bhavika Mantri](https://fivexl.io/specialist/bhavika-mantri/) and [Alexey Eremin](https://fivexl.io/specialist/alexey-eremin/) are Claude Certified Architects, and [Andrey Devyatkin](https://fivexl.io/specialist/andrey-devyatkin/) is a Claude Certified Developer.

If you're building with Claude on AWS and want a second pair of eyes on the architecture, [let's talk](https://fivexl.io/contact/).

### Open-source project updates

We build these tools for client work and keep them open source, so you can use them in your own AWS environments too. Here's what we released in November and the first days of December.

- **[CloudTrail to Slack 5.0.0](https://github.com/fivexl/terraform-aws-cloudtrail-to-slack/releases/tag/5.0.0)**  
  Sends notifications to Slack about changes in your AWS account, based on CloudTrail events. The Lambda now deploys a pre-built container image from FivexL's ECR (`use_pre_created_image = true` by default), so Terraform no longer builds anything during plan or apply. Set `use_pre_created_image = false` to keep the zip build. The Lambda moves to Python 3.15, and the release also fixes null configuration values, records dropped after CloudTrail digest files, and `rule_evaluation_errors_to_slack = false`, which now works. This is a major release with breaking changes: delete the old Lambda function before you apply, or the apply fails with a name conflict and alerts pause. `configuration` is now `slack_webhook_configuration`, `enable_eventbridge_notificaitons` is now `enable_eventbridge_notifications`, and you need Terraform 1.5.7 or later and AWS provider 6.58 or later. Read "Upgrading to 5.0.0" in the README before you upgrade.

- **Account Baseline** sets up the basic security and logging settings for every account in your AWS Organization.
  - [2.1.7](https://github.com/fivexl/terraform-aws-account-baseline/releases/tag/2.1.7) moves the IAM module from 5.52.2 to 6.8.2 and the S3 bucket module from 5.13.0 to 5.16.1. It also lets ALB and NLB access logs through the S3 bucket policies that deny uploads without server-side encryption headers.
  - [2.1.8](https://github.com/fivexl/terraform-aws-account-baseline/releases/tag/2.1.8) replaces IAM submodule paths that were removed in version 6 of the IAM module.
  - [2.1.9](https://github.com/fivexl/terraform-aws-account-baseline/releases/tag/2.1.9) passes `null` for logging buckets to the S3 bucket module 5.16.1. If you're upgrading, go straight to 2.1.9, which includes the fixes for 2.1.7.

- **[SSO Elevator 5.0.2](https://github.com/fivexl/terraform-aws-sso-elevator/releases/tag/5.0.2)**  
  Gives engineers temporary elevated access to AWS through IAM Identity Center and Slack, so nobody needs standing admin rights. This release pushes the Docker images to ECR through GitHub OIDC roles.

- **[lprobe v0.2.3](https://github.com/fivexl/lprobe/releases/tag/v0.2.3)**  
  Runs local health check probes inside container images on ECS, Docker and Kubernetes, so hardened images don't need `curl` or `wget`. This release patches Go CVEs, adds vulnerability scanning, and signs the releases, so you can check that the binary you download is the one we built. To see where lprobe fits into a hardened image, [download the Container Hardening Guide](https://fivexl.io/resources/container-security/container-hardening-guide/).

Upgrades like CloudTrail to Slack 5.0.0 take planning. If you'd rather have someone keep your AWS modules and security updates current, that's what our [managed AWS support](https://fivexl.io/retainer/) is for.

### Blog post updates

- **[FivexL Newsletter, October 2026](https://fivexl.io/blog/fivexl-newsletter-october-2026/)**  
  Missed last month? Catch up on SSO Elevator 5.0 and requesting AWS access from the command line, the Applied AI conference takeaways, the team's top five articles, and October's DevSecOps Talks and Agentic AI in DevOps episodes.

### Podcast: DevSecOps Talks

Our co-founder [Andrey Devyatkin](https://fivexl.io/specialist/andrey-devyatkin/) hosts the DevSecOps Talks podcast together with Paulina Dubas and Mattias Hemmingsson. Paulina is an independent Lead DevOps Engineer/Architect who spent the last decade building and shaping cloud platforms. Mattias is a former CISO at a car rental company, a certified pentester, and a cloud engineering enthusiast. Together they use the show to sanity-check new trends, share what actually works in the field, and translate "DevSecOps" from buzzword back into day-to-day practice.

<a href="https://podcasts.apple.com/us/podcast/the-devsecops-talks-podcast/id1503645730"><img src="/images/pod_cover.png" alt="DevSecOps Talks Podcast" style="max-width: 300px;" /></a>

In November and the first days of December, they released five new episodes: one on container defenses after the supermarket fridge attacks, one on rebuilding SaaS tools in-house, one on the bottlenecks that appear after AI writes the code, one on European cloud sovereignty, and one on personal projects for the Christmas break.

#### Episode #116 – Hot Fridges, sshole and New Container Defenses

A compromised fridge can mean spoiled stock, while exposed SSH can give attackers a route into your infrastructure. Andrey and Mattias connect those risks to practical defenses: keeping SSH off the public internet, removing shells and download tools from container images, and rebuilding images every week so patching becomes routine. The container practices from this episode are written up step by step in our [Container Hardening Guide](https://fivexl.io/resources/container-security/container-hardening-guide/).

[Listen to the full episode](https://devsecops.fm/episodes/116-hot-fridges-sshole-and-new-container-defenses/)

#### Episode #117 – SaaS: To Rebuild or Not to Rebuild?

Who fixes your AI-built tool when it breaks or a security flaw appears? Mattias, Andrey and Paulina debate whether escaping subscription costs is worth taking on maintenance, training and support, and where to draw the line between the software you sell and the tools that hold it up.

[Listen to the full episode](https://devsecops.fm/episodes/117-saas-to-rebuild-or-not-to-rebuild-/)

#### Episode #118 – 3 Bottlenecks After AI Writes the Code

Adding more coding agents can mean more conflicts instead of more completed work. Paulina and Mattias talk about why review, testing and CI/CD are the new bottlenecks, how to run only the tests that match a change, and how to work out how many agents your merge path can support.

[Listen to the full episode](https://devsecops.fm/episodes/118-3-bottlenecks-after-ai-writes-the-code/)

#### Episode #119 – European Cloud Sovereignty with Darragh Grealish

Darragh Grealish, an engineer at Datum, has spent much of the past decade modernizing applications for AWS. He explains why most of a cloud migration turns out to be a pipeline rewrite, why Kubernetes makes the API layer portable but not everything around it, and what public tenders mean for switching providers.

[Listen to the full episode](https://devsecops.fm/episodes/119-european-cloud-sovereignty-with-darragh-grealish/)

#### Episode #120 – What Are You Building This Christmas?

How do you make everyday chores easier without giving yourself more software to maintain? Andrey and Paulina share personal projects for managing a house, planning runs and keeping in touch with friends, with ideas to borrow for the Christmas break.

[Listen to the full episode](https://devsecops.fm/episodes/120-what-are-you-building-this-christmas-/)

{{< callout_cta heading="Want hardened containers or an AI agent PoC on AWS without pulling your team off the product?" cta_url="/contact" cta_text="Book a consultation" >}}

---

Made it till the end? Liked this newsletter? Forward it to a teammate or friend who lives in AWS as much as you do! Sharing is caring!
