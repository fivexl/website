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
    a: 'Use a separate AWS account, synthetic data, and a read-only staging API. Give the agent no production access and verify that direct calls to the staging API are rejected.'
  - q: 'Can I use my own framework and model with Amazon Bedrock AgentCore?'
    a: 'Yes, if your agent implements the Runtime protocol and can reach your model endpoint. The AWS SDK decorator is optional.'
  - q: 'How does AgentCore Runtime isolate sessions?'
    a: 'Serverless Runtime runs each session in a dedicated microVM and tears it down at session end. Your application still authorizes access to sessions, tools, and data.'
  - q: 'Why use AgentCore Runtime instead of building agents on AWS Lambda?'
    a: 'Runtime gives you session-scoped compute and supports multi-hour agent sessions. Lambda is also an option for short, stateless tasks.'
  - q: 'How long can an AgentCore agent session run?'
    a: 'The maximum is eight hours on serverless microVMs and 14 days on Runtime Instances. Configured idle and lifetime limits can end a session earlier.'
  - q: 'What is the difference between AgentCore Runtime v1 and v2?'
    a: 'V2 starts sessions from a snapshot. AWS made V2 the default for new runtimes in the [listed Regions](https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/) in November 2026. Check the platform version on existing runtimes.'
---
Start with one job. Give an agent a ticket ID and ask it to summarize the ticket from a staging API. Use synthetic tickets and give the agent permission to read a single record for the signed-in user. That is enough to learn whether the workflow is worth taking further.

Amazon Bedrock AgentCore gives you somewhere to run the agent and a way to expose the tool it needs. Start with Runtime and Gateway in a separate AWS account. Keep production credentials, data, and network routes out of the PoC.

<!--more-->

The diagram shows the call path. Point it at staging, verify authorization on the target API, and leave the optional tools off until the workflow needs them.

{{< diagram src="agentcore-poc.png" alt="Example call path from AgentCore Runtime through Gateway to application APIs. Memory, Code Interpreter, and Browser are optional." >}}

## Run the agent and scope its access

Deploy your agent to serverless **AgentCore Runtime** and implement the [service contract](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-service-contract.html) for the protocol you choose. Serverless Runtime gives each session a dedicated microVM. Authenticate the caller, bind the session ID to that user in your backend, and scope the execution role to the resources the agent needs. See [Runtime security best practices](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-security-best-practices.html).

For private targets that the Runtime itself needs to reach, use [Runtime VPC connectivity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-vpc.html) to attach network interfaces in your subnets and control traffic with security groups. [PrivateLink endpoints](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html) provide private access from your VPC to AgentCore APIs.

## Expose one read-only tool

Register a ticket lookup as an MCP tool in [AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-building.html). Authenticate callers at Gateway and carry the verified user identity through to the API. Have the API authorize each ticket lookup against that identity. Give Gateway a narrowly scoped credential for the target, or use a [supported user-delegated flow](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-outbound-auth.html) when the API needs to act on the user's behalf.

Gateway policies evaluate calls that pass through Gateway. Use target authorization, IAM, and network controls to block direct calls from the Runtime. [Temporal policy limits](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-session-based-temporal.html) apply to a policy session. Enforce any per-user quota across sessions separately.

## Add memory and tools when you need them

If the agent needs to pick up where a user left off, use **AgentCore Memory**. Derive actor IDs and namespaces from trusted tenant and user identity, then authorize reads and writes against that mapping. Filter sensitive data in your application before saving events, and define retention and deletion for both raw events and extracted records. See AWS's [namespace design patterns](https://aws.amazon.com/blogs/machine-learning/organizing-agents-memory-at-scale-namespace-design-patterns-in-agentcore-memory/).

{{< diagram src="agentcore-memory.png" alt="Application hooks may drop or mask personal data before writing conversation events. Memory strategies can derive longer-term records from those events." >}}

Use [Code Interpreter](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/code-interpreter-tool.html) for generated code and [Browser](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-tool.html) for web tasks. The agent or automation library drives the browser. Give these tools only the data, credentials, and network access they need.

Use serverless compute for this PoC. Consider **Runtime Instances** for GPUs or multi-day sessions. Agents sharing an instance can read one another's execution-role credentials. Put agents with different trust or permission requirements in separate instance sessions and compare the [EC2 cost plus management fee](https://aws.amazon.com/bedrock/agentcore/pricing/) with serverless pricing. See [Runtime Instances security](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-instances-security.html) and [session limits](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-instances-how-it-works.html).

## Test the boundary before expanding access

- Run the same ticket lookup as two users. Each should see only their own records. If you add memory, test cross-user reads there too.
- Try a direct API call from the Runtime and a ticket containing instructions to perform an unauthorized action. Expect the direct call and any unauthorized action to be denied.
- Cap execution time and tool calls. Review instrumented tool calls and outcomes, and record expected results for repeatable [evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html). If you add write tools, require human approval before the proposed change executes.

We covered these building blocks with Jyri Seiger from AWS. Watch the [webinar recording](/webinars/aws-agentcore/) or [subscribe to our newsletter](#email-subscription). For help taking a PoC further, see [Secure AI with Amazon Bedrock](/ai-to-production/).

{{< callout_cta heading="Planning an AI agent proof of concept on AWS?" cta_url="/contact" cta_text="Book a consultation" >}}

## Frequently asked questions

{{< faq >}}
