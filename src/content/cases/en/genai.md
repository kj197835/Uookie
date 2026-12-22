---
order: 1
group: featured
theme: AI UX
title: GenAI UX & Design Automation
subtitle: SmartThings Pro × AI
cardSummary: AI chatbot launched for building operators
summary: I designed the chatbot now sold with SmartThings Pro. Operators can control devices by chat. I’m now building a tool to generate Figma UI guides.
period: 2026.01 – present
role: Chatbot UX lead, solution architecture and design automation
note: Confidential work in progress. All screens and data are illustrative.
status:
  inProgress: true
  confidential: true
coverVisual: genai-hero
background:
  problem: Operators had to learn complex menus. Designers had to rebuild UI guides every time product requirements changed.
  context:
    - title: Complex B2B features
      body: SmartThings Pro has many features for running buildings and spaces, so operators face a steep learning curve just to find and use what they need.
    - title: Repetitive UI guides
      body: Every PRD change meant designers rebuilt the UI guide by hand, slowing delivery and weakening design–development consistency.
    - title: Multilingual quality
      body: For a global solution, inconsistent terms and tone in automatic translation erode trust in the product.
approach:
  heading: Turning requests into actions and requirements into UI guides
  items:
    - title: GenAI chatbot — replace and extend features
      body: Designed the top-level solution architecture and conversational UI of a generative-AI chatbot that replaces and extends SmartThings Pro features through conversation.
    - title: AI translation — rules first
      body: Built guidelines for automatic multilingual translation — core principles, tone and manner, format and localization rules, and a glossary — so it behaves consistently.
    - title: AI design automation — PRD to UI guide
      body: Planning and building a system, with Claude and Figma MCP, that reads PRDs in Confluence and Jira and generates Figma UI guides automatically.
    - title: AI shift for the team
      body: Led the adoption and operation of AI tools for the UX group (Gemini, ChatGPT, Claude, Midjourney, Firefly and more).
design:
  - label: GenAI chatbot
    heading: Controlling devices and checking energy reports in chat
    visual:
      id: genai-chatbot
      diagram: genai-chatbot
      description: Concept image of SmartThings Pro feature menus converging into one AI chatbot conversation
    points:
      - title: Features through conversation
        body: Designed SmartThings Pro features that used to live deep in menus — device control, schedules, energy reports — to run and answer through conversation.
      - title: Top-level solution architecture
        body: Designed how the generative-AI chatbot reaches SmartThings Pro's features and data.
      - title: Conversational UI
        body: Designed the conversational UI from a one-line request to confirming the result.
      - title: Sold as a SmartThings Pro feature
        body: The AI chatbot has been sold as a supported SmartThings Pro feature. The customer is confidential and not named.
  - label: AI design automation
    heading: PRD → AI-ready design tokens → Figma UI guide
    visual:
      id: genai-pipeline
      diagram: genai-pipeline
      description: Concept image of Claude reading Confluence and Jira PRDs and AI-ready design tokens through Figma MCP, mapping them, and generating a Figma UI guide
    points:
      - title: The PRD is the source
        body: Feature definitions in PRDs in Confluence and Jira are the starting point of every UI guide.
      - title: AI-ready design tokens
        body: Built and standardized design tokens, based on Atlassian's token system, that AI can read to interpret requirements.
      - title: Generated with Claude + Figma MCP
        body: Claude maps PRDs to tokens through Figma MCP and builds the UI guide in Figma automatically.
      - title: A mapping structure
        body: Designed the mapping between PRD, design system and UI guide, making clear which components and tokens each feature definition leads to.
impact:
  results:
    - Samsung sold the chatbot I designed as a SmartThings Pro feature.
    - I created a glossary and guidelines for tone and formatting across languages.
    - I led AI tool adoption in the UX group and defined how product requirements map to design tokens.
    - I’m building a tool that uses those rules to generate UI guides in Figma.
    - I applied the same principle to this portfolio. The website, PDF and Figma exports share one set of design tokens.
links:
  - label: SmartThings Pro — Samsung Business (official)
    url: https://www.samsung.com/sec/business/smartthingspro/
---
