---
title: 'FivexL Newsletter, November 2026'
author_id: FivexL
date: 2026-12-10
lastmod: 2026-12-10
description: 'FivexL Newsletter, November 2026: what the HashiCorp HCP Terraform breach means for your build pipeline, our free 88-page Container Hardening Guide, the Amazon Bedrock AgentCore webinar recording, CloudTrail to Slack 5.0.0 and lprobe v0.2.3.'
summary: 'What the HashiCorp HCP Terraform breach means for your build pipeline, our free 88-page Container Hardening Guide, the Amazon Bedrock AgentCore webinar recording, and new open-source releases.'
author: FivexL
author_link: https://fivexl.io/
category: Newsletter
panel_image: fivexl-newsletter-white-logo.png
tags: ['Newsletter', 'AWS', 'Cloud Engineering', 'Terraform', 'Container Security']
---

## Intro

Greetings!

Our November newsletter is here.

If your team runs Terraform, early December was a nervous week. HashiCorp spotted malicious activity in its own build systems, then found unauthorized access to HCP Terraform and switched the service off while it investigates. Security researchers say the attackers were after the secrets in the build pipelines of the Terraform providers for AWS, Azure and Google Cloud, the providers you probably use too. As of 10 December, HashiCorp says it has found no sign that any published release was tampered with.

The attack went after what most build pipelines hold: secrets and long-lived keys. Anyone who can run code in a pipeline can usually read them.

Protecting your build is one of the topics in our first free guide, the [FivexL Container Hardening Guide](https://fivexl.io/resources/container-security/container-hardening-guide/). It's 88 pages on how we build and run hardened container images on AWS, including how to keep long-lived keys out of your builds. Our container hardening tool [lprobe](https://github.com/fivexl/lprobe/releases/tag/v0.2.3) also got a security update.

<!--more-->

## Free guide: FivexL Container Hardening Guide

<a href="https://fivexl.io/resources/container-security/container-hardening-guide/"><img src="/resources/container-security/container-hardening-guide/card.png" alt="FivexL Container Hardening Guide" style="max-width: 500px;" /></a>

A container image usually ships with more than the application needs, and every extra tool makes an attacker's next step easier once they're inside. The guide shows how we remove them and what we put in their place, from the base image to the running task.

Across 27 practices, with examples for Amazon ECS and Kubernetes, you'll learn how to:

- Start from a minimal base image, with no shell, no package manager and no download tools.
- Keep build secrets out of the image, and use OIDC instead of static keys in CI.
- Scan every image before it merges or ships.
- Attach an SBOM and provenance, and sign the image.
- Run with a read-only root filesystem.

It's for engineers who build container images, teams running containers on ECS or EKS, and platform teams that own CI and base images. We review it every quarter.

{{< button_cta url="/resources/container-security/container-hardening-guide/" text="Download the free guide" >}}

## Events

### Amazon Bedrock AgentCore: run an AI agent proof-of-concept without touching your product

On 11 November, [Vladimir Samoylov](https://fivexl.io/specialist/vladimir-samoylov/) (Partner and Principal Consultant, FivexL) and Jyri Seiger (Senior Solutions Architect for Startups, AWS) showed how to run an AI agent proof-of-concept on AWS without exposing your production environment, your customer data or your existing auth layer.

Watch it if an AI agent is on your roadmap and you want to find out whether it's worth building before you pull engineers off the product.

[Watch the full recording](https://www.youtube.com/live/APpN-wAf1_0)

## Updates

### Certified in the Claude Partner Network

Our team is now Certified in the Claude Partner Network. Our people hold Claude certifications, and we are building from here. Learn more about the program: [claude.com/partners](https://claude.com/partners)

<img src="claude-certified-services-partner.png" alt="Claude Partner Network - Certified Services Partner" style="max-width: 400px;" />

### Open-source project updates

We build these tools for client work and keep them open source, so you can use them in your own AWS environments too. Here's what we released in November and the first days of December.

- **[lprobe v0.2.3](https://github.com/fivexl/lprobe/releases/tag/v0.2.3)**  
  Runs local health check probes inside container images on ECS, Docker and Kubernetes, so hardened images don't need `curl` or `wget`. This release patches Go CVEs, adds vulnerability scanning and signs the releases, so you can check that the binary you put in your image is the one we built.

- **[CloudTrail to Slack 5.0.0](https://github.com/fivexl/terraform-aws-cloudtrail-to-slack/releases/tag/5.0.0)**  
  Sends notifications to Slack about changes in your AWS account, based on CloudTrail events. The Lambda function now ships as a ready-made container image, so Terraform no longer has to build anything when you deploy, and the release fixes several bugs. It has breaking changes: delete the old Lambda function before you upgrade, or your alerts will pause, and two settings have new names. Read "Upgrading to 5.0.0" in the README before you upgrade.

- **Account Baseline** sets up the basic security and logging settings for every account in your AWS Organization.
  - [2.1.7](https://github.com/fivexl/terraform-aws-account-baseline/releases/tag/2.1.7) moves the IAM module from 5.52.2 to 6.8.2 and the S3 bucket module from 5.13.0 to 5.16.1. It also lets ALB and NLB access logs through the S3 bucket policies that deny uploads without server-side encryption headers.
  - [2.1.8](https://github.com/fivexl/terraform-aws-account-baseline/releases/tag/2.1.8) replaces IAM submodule paths that were removed in version 6 of the IAM module.
  - [2.1.9](https://github.com/fivexl/terraform-aws-account-baseline/releases/tag/2.1.9) passes `null` for logging buckets to the S3 bucket module 5.16.1. If you're upgrading, go straight to 2.1.9, which includes the fixes for 2.1.7.

- **[SSO Elevator 5.0.2](https://github.com/fivexl/terraform-aws-sso-elevator/releases/tag/5.0.2)**  
  Gives engineers temporary elevated access to AWS through IAM Identity Center and Slack, so nobody needs standing admin rights. This release pushes the Docker images to ECR through GitHub OIDC roles.

### Blog post updates

- **[FivexL Newsletter, October 2026](https://fivexl.io/blog/fivexl-newsletter-october-2026/)**  
  Missed last month? Catch up on SSO Elevator 5.0 and requesting AWS access from the command line, the Applied AI conference takeaways, the team's top five articles, and October's DevSecOps Talks and Agentic AI in DevOps episodes.

### Podcast: Agentic AI in DevOps

Some of FivexL members are part of [Sirob Technologies](https://www.linkedin.com/company/sirob-technologies/), building [B.O.R.I.S](https://getboris.ai) — an infrastructure context layer. AI agents lose your environment the moment a session ends. B.O.R.I.S keeps the context across AWS, GitHub, and Slack, so every answer starts from how your stack actually works.

Building an agent in production teaches you things you can't learn from reading about agents. That's why Fernando Goncalves, Andrey Devyatkin, and Vladimir Samoylov run live sessions to share what's actually happening when you run AI agents against real systems.

<a href="https://podcasts.apple.com/us/podcast/agentic-ai-in-devops/id1890702822"><img src="/images/Agentic-ai-in-devops-podcast-square.png" alt="Agentic AI in DevOps" style="max-width: 300px;" /></a>

Four episodes came out in November and the first days of December.

- **[Episode #25 - 5 Building Blocks for Agents That Run on Their Own](https://podcasts.apple.com/us/podcast/25-5-building-blocks-for-agents-that-run-on-their-own/id1890702822?i=1000801529060)**  
  Deploy checks, failing pipelines and overnight alerts keep arriving after the laptop closes. Andrey and Fernando walk through five building blocks for agents that handle these jobs on their own: tools that read live data, tracing, existing harnesses, GitHub Actions and AWS runtimes, and the sandbox and network controls that contain each run.

- **[Episode #26 - Is Your CI/CD Ready for Six Repos an Hour?](https://podcasts.apple.com/us/podcast/26-is-your-ci-cd-ready-for-six-repos-an-hour/id1890702822?i=1000803257716)**  
  A merged security patch can leave production vulnerable while it waits for approval, and agents pushing to six repositories an hour put even more pressure on pipelines built for one daily push. Andrey, Vladimir and Fernando look at Dependabot noise, infrastructure context for triage, time to deploy, restartable services and cross-model review.

- **[Episode #27 - Stop Waiting for CI to Catch Bugs with Paul Stack](https://podcasts.apple.com/us/podcast/27-stop-waiting-for-ci-to-catch-bugs-with-paul-stack/id1890702822?i=1000804452156)**  
  Every bug found in CI sends an agent's work back through another costly loop. Andrey and Fernando talk with Paul Stack about Swamp's repeatable workflows, checking changes locally in a fresh agent context, the limits of attestations, black-box release tests, and architecture rules that let humans focus on issues and plans.

- **[Episode #28 - Who Touched Production? Your AI Agent Needs a Badge](https://podcasts.apple.com/us/podcast/28-who-touched-production-your-ai-agent-needs-a-badge/id1890702822?i=1000805781023)**  
  When an AI agent changes production using someone's credentials, the logs blame the credential owner. Andrey and Vladimir look at workload identity with SPIFFE, compare the approaches of AWS, Google Cloud and Microsoft, and discuss scoped permissions, revocation, delegation and the gaps in MCP authorization.

Want to see what B.O.R.I.S can do? [Join the waiting list](https://www.getboris.ai/#waitlist) to try the free version, or [book a demo](https://www.getboris.ai/book-a-demo/).

### Podcast: DevSecOps Talks

Our co-founder [Andrey Devyatkin](https://fivexl.io/specialist/andrey-devyatkin/) hosts the DevSecOps Talks podcast together with Paulina Dubas and Mattias Hemmingsson. Paulina is an independent Lead DevOps Engineer/Architect who spent the last decade building and shaping cloud platforms. Mattias is a former CISO at a car rental company, a certified pentester, and a cloud engineering enthusiast. Together they use the show to sanity-check new trends, share what actually works in the field, and translate "DevSecOps" from buzzword back into day-to-day practice.

<a href="https://podcasts.apple.com/us/podcast/the-devsecops-talks-podcast/id1503645730"><img src="/images/pod_cover.png" alt="DevSecOps Talks Podcast" style="max-width: 300px;" /></a>

In November and the first days of December, they released five new episodes. If you only have time for one, start with #116 on container defenses.

#### Episode #116 – Hot Fridges, sshole and New Container Defenses

A compromised fridge can mean spoiled stock, while exposed SSH can give attackers a route into your infrastructure. Andrey and Mattias connect those risks to practical defenses: keeping SSH off the public internet, removing shells and download tools from container images, and rebuilding images every week so patching becomes routine. The container practices they discuss are written up step by step in our [Container Hardening Guide](https://fivexl.io/resources/container-security/container-hardening-guide/).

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

{{< callout_cta heading="Want a second pair of eyes on your container images?" cta_url="/contact" cta_text="Book a consultation" >}}

---

Liked this newsletter? Forward it to a teammate or friend who lives in AWS as much as you do.
