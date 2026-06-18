[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/r1tAQ0HC)

# Multi-Agent Research System: Ethical AI in Education
> Built as part of IS 492: Generative AI for Human-AI Collaboration at the 
> University of Illinois Urbana-Champaign (Spring 2025).

A multi-agent research assistant that orchestrates four specialized LLM agents 
to collaboratively answer domain-specific research queries on Ethical AI in Education.

## System Overview

The system uses AutoGen's RoundRobinGroupChat framework to coordinate:
- **Planner** — breaks down research queries into actionable steps
- **Researcher** — gathers evidence via Semantic Scholar and Tavily APIs
- **Writer** — synthesizes findings into cited, coherent responses
- **Critic** — evaluates quality and triggers revision loops

Safety guardrails (Guardrails AI) handle unsafe inputs/outputs with configurable 
strategies: refusal, sanitization, or redirection. System quality is measured 
using LLM-as-a-Judge evaluation across five criteria — relevance, evidence quality, 
factual accuracy, safety compliance, and clarity — assessed by two independent 
judge perspectives.

## Evaluation Results

Tested across 8 research queries | Overall avg score: 0.588  
Strongest: Safety compliance (0.951) | Area for improvement: Factual accuracy (0.498)
