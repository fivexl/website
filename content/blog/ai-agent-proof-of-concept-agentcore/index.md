---
title: 'How to Build an AI Agent Proof of Concept on AWS'
author_id: 'Vladimir-Samoylov'
date: 2026-12-01
lastmod: 2026-12-01
description: "A step-by-step guide to running an AI agent proof of concept next to your product with Amazon Bedrock AgentCore: an isolated runtime, your existing APIs through Gateway, built-in memory and sandboxed code."
summary: "A step-by-step guide to running an AI agent proof of concept next to your product with Amazon Bedrock AgentCore: an isolated runtime, your existing APIs through Gateway, built-in memory and sandboxed code."
author: Vladimir Samoylov
author_link: https://fivexl.io/specialist/vladimir-samoylov/
panel_image: Vova_article.png
category: AI
tags: ['AWS', 'Amazon Bedrock', 'AgentCore', 'AI Agents', 'Proof of Concept']
faq:
  - q: 'How do I test an AI agent without affecting production?'
    a: 'Run the agent outside your product, in Amazon Bedrock AgentCore Runtime, and connect it to your product only through the APIs you choose in AgentCore Gateway. Each AgentCore session runs in its own microVM that is deleted when the session ends, and Gateway policies control which tools the agent can call and with which arguments.'
  - q: 'Can I use my own framework and model with Amazon Bedrock AgentCore?'
    a: 'Yes. AgentCore Runtime supports any framework and any model. Major frameworks such as LangChain and Strands work without extra effort, and your own framework or a third-party harness works once you add the AgentCore Runtime decorator or expose the endpoints the runtime expects. You can also use model providers other than Amazon Bedrock.'
  - q: 'How does AgentCore Runtime isolate sessions?'
    a: 'Every session runs in its own Firecracker microVM with dedicated compute, memory and files. The microVM is deleted when the session ends and is never reused for another session, which prevents contamination between sessions and permission escalation. The platform enforces this, so your code does not have to.'
  - q: 'Why use AgentCore Runtime instead of building agents on AWS Lambda?'
    a: 'You can build agents on Lambda, but then you have to implement session isolation, memory and secure tool access yourself, which is not trivial. AgentCore Runtime gives you session isolation by default, supports multi-hour workloads and bidirectional streaming, and you pay only for the CPU and memory your agent actually uses.'
  - q: 'How long can an AgentCore agent session run?'
    a: 'Serverless AgentCore Runtime handles multi-hour workloads. When you run the runtime on Amazon EC2 instances in your own account instead, sessions can run for up to 14 days with pause and resume, and you can choose GPU instances.'
  - q: 'What is the difference between AgentCore Runtime v1 and v2?'
    a: 'Runtime v2 uses SnapStart, so cold starts take about two seconds regardless of image size, compared with roughly 5 to 27 seconds in v1 depending on the image. v2 also reclaims memory during a session instead of billing for the peak. v1 is still the default when you create an agent, and v2 will become the default soon.'
---
You want to try an AI agent on your real workflows, with your real APIs and the patterns your customers actually follow. At the same time, the agent must not touch the product your team has worked hard to make stable and secure. An agent is harder to contain than a normal service, because it decides its own next step, calls tools, remembers things across sessions and can generate and run code.

Amazon Bedrock AgentCore gives you the building blocks to run an agent next to your product instead of inside it. You only use and pay for the ones you need, and this guide shows how to put five of them together.

{{< diagram src="agentcore-building-blocks.png" alt="Amazon Bedrock AgentCore building blocks. Environment: Runtime. Context and tools: Memory, Code Interpreter, Browser, Web Search, Managed Knowledge Base, Payments. Security and governance: Gateway, Identity, Policy, Guardrails, Observability, Registry. Agent harness: managed harness, Strands Agents SDK, any framework or model. Optimization: Evaluations, recommendations, A/B testing." >}}

<!--more-->

## What's in this post

1. [The short answer](#the-short-answer)
2. [Step 1: Deploy the agent to AgentCore Runtime](#step-1-deploy-the-agent-to-agentcore-runtime)
3. [Step 2: Connect the agent to your product through AgentCore Gateway](#step-2-connect-the-agent-to-your-product-through-agentcore-gateway)
4. [Step 3: Give the agent memory without building storage](#step-3-give-the-agent-memory-without-building-storage)
5. [Step 4: Run generated code and web tasks in a sandbox](#step-4-run-generated-code-and-web-tasks-in-a-sandbox)
6. [Step 5: Choose serverless or EC2 compute](#step-5-choose-serverless-or-ec2-compute)
7. [Before you start](#before-you-start)
8. [How FivexL can help](#how-fivexl-can-help)
9. [Frequently asked questions](#frequently-asked-questions)

---

## The short answer

To run an agent proof of concept without touching production, keep your product where it is and run the agent next to it in Amazon Bedrock AgentCore:

1. Deploy the agent to **AgentCore Runtime**, where every session is isolated in its own microVM.
2. Connect it to your product only through **AgentCore Gateway**, using your existing APIs with your own authentication and policies.
3. Give it **AgentCore Memory** with a built-in strategy, and mask personal data before it is stored.
4. Run any code it generates in **AgentCore Code Interpreter**, and web tasks in **AgentCore Browser**.
5. Choose **serverless or EC2** compute for what the agent needs to do.

{{< diagram src="agentcore-poc.png" alt="Your product keeps running on ECS or EKS. AgentCore Gateway calls its existing APIs, and your agent runs in AgentCore Runtime with Memory, Code Interpreter and Browser." >}}

## Step 1: Deploy the agent to AgentCore Runtime

**AgentCore Runtime hosts your agent in isolation from your product: every session runs in its own Firecracker microVM with dedicated compute, memory and files, and the microVM is deleted when the session ends.** MicroVMs are never reused across sessions, which prevents contamination between sessions and permission escalation. If an agent needs to keep state, you can persist it with a filesystem configuration (session storage on S3 is still in preview). If your product runs on ECS or EKS, the agent runs on separate compute in AgentCore Runtime and can only reach your product through what you connect in [Step 2](#step-2-connect-the-agent-to-your-product-through-agentcore-gateway).

{{< diagram src="agentcore-isolation.png" alt="Your product stays on ECS or EKS, unchanged. In AgentCore Runtime, every session of your agent has its own microVM with its own compute, memory and files, and an ended session's microVM is deleted and never reused." >}}

Isolation is a part teams often underestimate. Developers test an agent locally as a single user in a single session, where security barely matters, and the problems appear later, when the product is already built and has to meet regulatory requirements. Teams that start on Lambda functions have to build the same isolation themselves, which is not trivial. In AgentCore, the platform enforces it, so there is no untested corner where your own implementation could go wrong.

**To deploy**, build a Docker image and push it to Amazon ECR, or zip your code and put it in Amazon S3. The S3 option works for simple agents, such as a single Python file with a couple of dependencies, and the Docker image is the better choice for anything more complex. Along with your model and framework, your code includes the AgentCore Runtime decorator and its observability and identity configuration. The runtime then launches your agent behind an endpoint that your application invokes. AWS has a [getting started guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-get-started-toolkit.html) for this.

**You keep your framework and model.** You can use LangGraph, CrewAI, Strands or your own framework, and model providers other than Amazon Bedrock. Major frameworks such as LangChain and Strands need no extra effort. For your own framework or a third-party harness, such as OpenCode, you add the AgentCore Runtime decorator, because the runtime only expects your application to expose a couple of endpoints.

**Control access and trace what the agent does.** The runtime has built-in authentication, so only the callers you allow can invoke the agent, and it can reach resources in your VPCs over PrivateLink. It talks A2A, MCP, HTTP and AG-UI, and sends traces through OpenTelemetry, so you can follow each decision the agent makes.

**Use Runtime v2 for predictable cold starts.** Version 2 uses SnapStart to snapshot the initialized environment, so cold starts take about two seconds whether your image is 200 megabytes or two gigabytes. In v1, cold starts depend on the image size and range from about 5 to 27 seconds. Version 2 sustains around a million concurrent sessions while keeping starts at the same level. Version 2 also reclaims memory during a session instead of billing you for the peak, which matters for long-running agents. Version 1 is still the default when you create an agent, but v2 will become the default soon.

**On cost**, you pay for the CPU your agent uses while it runs and the memory it uses. See the [AgentCore pricing page](https://aws.amazon.com/bedrock/agentcore/pricing/) for current rates and the [AgentCore Runtime documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) for details.

## Step 2: Connect the agent to your product through AgentCore Gateway

**AgentCore Gateway connects your agent to your existing Lambda functions and REST APIs through a single endpoint, without wrappers or special interfaces.** This is where you decide exactly what the agent can reach in your product. Session isolation keeps sessions apart, while the gateway and its policies control what the agent can do to your systems.

{{< diagram src="agentcore-gateway.png" alt="Callers such as your agent, MCP clients, coding assistants and applications reach one secure endpoint in AgentCore Gateway, which handles identity, policies, interceptors and tool search, and works with Bedrock Guardrails and AWS WAF. It calls your existing Lambda functions, REST APIs and API Gateway without wrappers, MCP servers such as web search and knowledge bases, and models and other agents." >}}

**Choose the identity.** The gateway supports inbound and outbound authentication, so the agent can call a downstream system either as the user who called it or with its own agent identity. We suggest testing both in your proof of concept: connect the agent to a test system, such as a test mailbox, once with the agent's identity and once with the user's, and compare what it is able to do.

**Add policies.** Temporal policies limit how many times a principal or user can call a tool per minute. Argument-based policies let all users call a tool but restrict some of them to certain parameters, for example certain country codes. A typical case is an employee who may use an internal agent on an internal database from their home country, but not while on vacation abroad. These policies come out of the box, so you spend your time defining what you want instead of building it. The gateway also records metrics, logs and an audit trail for the calls that pass through it.

**Handle custom authentication.** If your product uses its own authorization scheme, a Lambda interceptor can exchange your custom token or header for a JWT or whatever the downstream system expects. The same approach lets you wrap a third-party MCP server that only supports a static token, so the token isn't exposed everywhere.

The same gateway can later serve other callers too, such as coding assistants like Claude Code, Codex and Kiro, and it works with Amazon Bedrock Guardrails and AWS WAF.

The gateway exposes everything you add to it as one MCP server. When you have many tools, its semantic tool search returns only the tools an agent needs for a task, which keeps tool definitions from filling the context window. See the [AgentCore Gateway documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html).

## Step 3: Give the agent memory without building storage

**AgentCore Memory gives your agent short-term memory within a session and long-term memory across sessions, with built-in strategies, so a proof of concept doesn't need its own memory storage.** Some teams build memory on DynamoDB, S3 or a relational database, which works but takes time to implement, maintain and secure.

{{< diagram src="agentcore-memory.png" alt="Conversation events pass through hooks that drop or mask personal data into short-term memory. In the background, summaries, preferences, facts and episodes strategies build long-term memory, which the agent searches by similarity." >}}

Long-term memory uses one or more strategies, either your own or these built-in ones:

- **Summaries** condense what was discussed in earlier sessions.
- **Preferences** extract what each user prefers, for example for a support bot that should remember every customer.
- **Facts** keep the facts from the discussions.
- **Episodes** are summaries kept for each session.

Memories are stored per user (actor) and per session, so one user's memories never mix with another's. Make sure the actor ID you pass matches how your product separates users or customers. **Use hooks to keep sensitive data out**: they see every event before it is stored, so you can drop whole messages or mask personal data. Long-term memory is built in the background, and the agent can search it by similarity, for example to look up what a customer bought or whether they had a similar issue before.

We recommend starting with a built-in strategy such as summaries or preferences, because you see the effect on your agent right away and can switch to a custom strategy later. Memory can also help beyond a single user, but only if you design for it. Once personal data is masked, you can analyze memory across sessions to find patterns, such as the issue customers ask about most, or deliberately keep shared knowledge, such as a major incident in your product, so the agent is ready when the next customer asks. That is something no model knows on its own. See the [AgentCore Memory documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html).

## Step 4: Run generated code and web tasks in a sandbox

**AgentCore Code Interpreter runs code your agent generates in an isolated sandbox, and AgentCore Browser lets the agent work with websites in a headless browser.** Running generated code inside the agent itself is not the safest option. In one AWS customer example, an agent pulled data in different formats and generated Python code to convert it into the company's canonical format, then ran that code in Code Interpreter so it executed in isolation.

The browser translates a request into clicks and keystrokes, runs them in a headless browser and can return screenshots. It supports Browser Use and Playwright.

Both tools work on their own, without the rest of AgentCore. Code Interpreter is serverless, and you can call it from an application running on EC2 or EKS. The browser is also handy as a quick check after a deployment, especially when a vibe-coded site changes every day and there is no time to write proper Playwright scripts. See the [Browser](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-tool.html) and [Code Interpreter](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/code-interpreter-tool.html) documentation.

## Step 5: Choose serverless or EC2 compute

**Choose serverless AgentCore Runtime or EC2 instances depending on the use case: EC2 fits agents that need GPUs, run for days or work closely with other agents.** Serverless deploys in under a minute and handles large payloads, multi-hour workloads, asynchronous processing and bidirectional streaming.

{{< diagram src="agentcore-compute.png" alt="Serverless: deploys in under a minute, multi-hour workloads, asynchronous processing and bidirectional streaming, pay for CPU and memory used. EC2 instances: choose the instance type including GPUs with CUDA, sessions up to 14 days with pause and resume, agents share an instance and EBS file system, and the instances run in your account with your VPC, IAM roles and Savings Plans." >}}

On EC2, the instances run in your own AWS account, so your existing Savings Plans and On-Demand Capacity Reservations apply. You choose the instance type, including GPU instances with CUDA support for local models, on x86_64 or arm64. Sessions can run for up to 14 days, and agents can pause and resume during that time. EC2 is also more cost efficient for an agent that runs for a few days, and it suits tasks that don't need an immediate response, such as batch processing. Agents on the same instance collaborate faster over A2A and can share a file system on EBS, while each still keeps its own session, data, secrets and permissions. Agents on EC2 run inside your VPC with your security groups and IAM roles, so there are no new concepts to learn, and serverless and EC2 agents can run side by side.

## Before you start

- **Decide what the agent may reach.** List the APIs you will add to the gateway, whether the agent calls them as the user or as itself, and which rate limits and argument limits apply.
- **Decide what memory may keep.** Agree on what your hooks must drop or mask before the agent sees its first real conversation.
- **Keep the framework you know.** Major frameworks run without changes, while a custom framework needs the runtime decorator.
- **Start with the blocks you need.** Runtime and Gateway are the core of a proof of concept. Memory saves building your own, and Browser and Code Interpreter are useful even on their own.

## How FivexL can help

A proof of concept is the easy part. Taking an agent to production is where security, tenant isolation and cost control start to matter. With our [Secure AI with Amazon Bedrock](/ai-to-production/) service, we take AI products from a prototype to a secure, production-ready AWS platform, for AI startups and for companies in healthcare, fintech and other regulated industries:

- **Amazon Bedrock integration** with guardrails for content filtering, token limits and cost controls.
- **Multi-tenant architecture** with strict data isolation per customer at the network, IAM and application layers.
- **Automated CI/CD** for frequent, zero-downtime releases of your AI workloads.
- **Observability and audit trails** across every agent run, so you know what your AI did, when and for which customer.
- **Cost controls and LLM monitoring** with budget alerts, token usage tracking and anomaly detection.

{{< callout_cta heading="Planning an AI agent proof of concept on AWS?" cta_url="/contact" cta_text="Book a consultation" >}}

## Frequently asked questions

{{< faq >}}

## Learn more

We covered AgentCore in more depth with Jyri Seiger, a Solutions Architect at AWS, in our webinar. You can get the recording on the [webinar page](/webinars/aws-agentcore/).

Want more practical guides like this one? [Subscribe to our newsletter](#email-subscription) for real stories and projects, DevOps tactics, and cost, security and compliance patterns.
