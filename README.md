# Open Source Discovery Agent

A full-stack agentic AI application that helps users discover, evaluate and compare open-source alternatives to proprietary software.

## Overview

Finding suitable open-source software requires more than generating recommendations. Users need to understand whether a project is actively maintained, meets their requirements and provides a viable alternative.

This application combines a conversational interface, a large language model (LLM), an iterative agent loop, database retrieval and live GitHub API integration to support informed software selection.

Rather than relying solely on the model's existing knowledge, the agent dynamically selects tools, retrieves external information, evaluates results and determines whether additional information is needed.

## Features

- Conversational user interface
- Iterative agent reasoning loop
- Dynamic tool selection and execution
- Dynamic request parameters
- Open-source software discovery
- Live GitHub repository health checks
- Conversation history management
- Context-aware follow-up questions
- Evidence-informed recommendations

## System Architecture

The application consists of five main layers:

| Layer | Responsibility |
|---|---|
| Frontend | User interaction and response presentation |
| Backend | Request handling and conversation management |
| Agent Loop | Reasoning, tool selection, execution and iteration |
| AI Provider | Language model inference |
| Tools | Database retrieval and external API integration |

## Agent Workflow

1. The user submits a request through the frontend.
2. The backend processes the request and retrieves the conversation context.
3. The AI model evaluates the request and determines which tools are needed.
4. The agent executes the selected tools using dynamic parameters.
5. Tool results are returned to the model for further evaluation.
6. The agent repeats the process when additional information is required.
7. A final recommendation is generated and presented to the user.

## Available Tools

### search_swaps

Searches a database of open-source software to identify alternatives based on user requirements.

### check_health

Retrieves live GitHub API data to help determine whether a software project is actively maintained.

## Agent Classification

- **Agent type:** Tool-calling AI agent
- **Architecture:** Single-agent system
- **Reasoning pattern:** Iterative reasoning and action
- **Autonomy:** Bounded autonomy
- **Memory:** Conversation state
- **Application domain:** Software discovery and decision support

## Technology

- JavaScript
- Large Language Model APIs
- GitHub REST API
- Database integration
- Function calling
- Backend orchestration

## Learning Objectives

This project explores the fundamental principles of AI application engineering, including:

- Building full-stack AI applications
- Designing and implementing agent loops
- Integrating language models with external tools
- Managing dynamic request parameters
- Maintaining conversation state
- Connecting AI applications to external APIs
- Understanding agentic AI architecture
- Managing agent autonomy and execution limits

## Future Improvements

- Software licence compatibility checks
- Dependency and vulnerability assessments
- Structured model outputs
- Agent execution monitoring
- Automated testing
- Tool execution logging
- Error handling and retry strategies
- Token usage and cost monitoring
- Improved accessibility and user experience

## Acknowledgements

This project was developed as part of my hands-on learning in AI application engineering and agentic AI architecture, following the Scrimba AI Engineering curriculum.
