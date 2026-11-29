---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: “From AI Prototype to Production – Deploying and Operating Enterprise AI on AWS Cloud”

### Event Information

- **Event:** Enterprise AI on AWS Cloud – From AI Prototype to Production
- **Date and time:** 09:00 – 12:00, November 14, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City, Vietnam
- **Role:** Attendee

### Event Objectives

- Clarify the gap between an AI prototype and an enterprise AI system running in production
- Introduce security, scalability and cost optimization practices for AI on AWS
- Present Amazon Bedrock AgentCore and Strands Agents for building and operating AI agents

### Key Highlights

#### Academic AI vs. Enterprise AI

- Enterprises need **business value**, not just a working demo
- Data is **real and constantly changing**
- Systems must serve **millions of users** and operate **24/7**

#### Security for AI systems

- **AWS KMS**: protects data privacy through encryption
- **AWS IAM**: controls who and what can access resources
- **Guardrails**: handles AI-specific risks

#### Elastic scalability

- **AWS Lambda**, **Auto Scaling** and **Load Balancer** let the system scale with real traffic

#### Amazon Bedrock AgentCore

- **Identity**: authenticates users into the agent, and the agent out to external tools
- **Gateway**: authorizes tool access with OAuth
- **Memory**: provides both short-term and long-term memory for agents

#### Strands Agents

- A **router** assigns tasks to specialized agents
- An **approval gate** is required before sensitive actions are executed

#### Cost optimization

- Use a **large model to orchestrate** and **small models to execute**
- **Cache** repeated questions to avoid unnecessary model calls

### What I Learned

#### Production mindset

- Moving AI to production is an **operations problem**: security, scalability, cost and identity
- A demo that works is only the starting point; operating it reliably is the real challenge

#### Agent security

- Agents need **controlled access** to tools and data
- Sensitive actions should always go through an **approval step**

#### Cost efficiency

- Use **the right model for the right task** to keep costs low

### Application to Work

- **Apply AgentCore Identity concepts** to the security direction of my workshop project
- **Explore Guardrails** to handle AI-specific risks in future AI features
- **Design with least privilege**: combine IAM and KMS when building AI-powered services
- **Optimize cost**: experiment with orchestrator/executor model combinations and caching

### Event Experience

The session helped me understand the gap between an AI demo and a system that runs in production on AWS.

#### Most useful content
- The part on **security and access control for AI agents (AgentCore Identity)** was the most valuable for me, as it is close to the security direction of my workshop project.

#### Learning from the speakers
- The speakers used a **kitchen analogy** to explain how agents, routers and tools work together, which made the concepts much easier to follow.

#### Next steps
- Learn more about **Guardrails**
- Study how to **optimize cost** when using AI models

#### Event photos

![Group photo at the Enterprise AI on AWS Cloud event](/images/4-EventParticipated/4.3-Event3/event3-group-photo.jpg)

> Overall, the event showed me that bringing AI to production is not only about the model, but about security, scalability, identity and cost – the operational foundations that make AI useful for enterprises.
