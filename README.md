# Multinex Skill: Autonomous QA Inspector 🛡️

[![NPM Version](https://img.shields.io/npm/v/@multinex/skill-autonomous-qa.svg)](https://npmjs.com/package/@multinex/skill-autonomous-qa)
[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](https://opensource.org/licenses/MIT)

**Autonomous Quality Assurance and Remediation Inspector for production-readiness code reviews.**

This repository contains the official Multinex AI "Skill" configuration for the Autonomous QA Agent (Agent 1 in the CI/CD Pipeline). It is designed to be injected into an LLM's context window to instantly equip it with the ability to deeply evaluate code directories, identify production gaps (race conditions, memory leaks, unvalidated inputs), and autonomously apply remediations.

## Quick Start

To equip your AI agent with this skill, you can simply instruct your LLM to read the `SKILL.md` file, or if you use an agent framework:

```bash
npm install @multinex/skill-autonomous-qa
```

Then in your agent setup:
```typescript
import fs from 'fs';
import path from 'path';

// Load the skill instructions into the system prompt
const qaSkill = fs.readFileSync(
  path.resolve('./node_modules/@multinex/skill-autonomous-qa/SKILL.md'), 
  'utf-8'
);

const systemPrompt = `You are an AI Agent. Adopt the following skill:\n\n${qaSkill}`;
```

## LLM Inference (`llms.txt`)

This repository fully supports the `llms.txt` standard. LLMs can directly infer the capabilities of this skill by reading the [`llms.txt`](./llms.txt) file at the root of this repository.

## Features
- **Deep Analysis:** Maps dependency graphs and data flows.
- **Autonomous Remediation:** Authorized to modify code to fix gaps without altering business logic.
- **Strict JSON Output:** Generates a highly detailed, parseable changelog and `production_ready_score` for CI/CD routing.

---
*Built with precision by the [Multinex AI](https://multinex.ai) Engineering Team.*