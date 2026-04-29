# Strand Agents + Self hosted Demo

Custom agent on your desktop using Ollama and the Strand SDK. This example demonstrates how to create a simple agent that can interact with a local language model using the Strand SDK and Ollama.

## What are Agents and LLMs?

TLDR; Agents run tools and use LLMs to decide which tools to run and what to say. Agents can make many requests to llms until the goal is achieved. In this demo, we will create a simple agent that can respond to user input using a local language model hosted with Ollama. The agent will be able to understand user queries and generate appropriate responses based on the capabilities of the language model.

Agents are autonomous programs that can perform tasks, make decisions, and interact with users or other systems. In this demo, we will create a simple agent that can respond to user input using a local language model hosted with Ollama.

LLMs (Language Models) are a type of artificial intelligence model that can understand and generate human language. They are trained on large datasets of text and can be used for a variety of applications, including chatbots, content generation, and more. In this demo, we will use a local LLM hosted with Ollama to power our agent's responses.

## Why is this useful?

This demo also shows examples on how to make custom tools for agents to use, and how to integrate with a local LLM using the Strand SDK. This can be useful for developers who want to create their own agents that can run on their local machines, without needing to rely on external APIs or services.

When you are ready to take the next steps and deploy your agent for other users to interact with, you can deploy your stand agents to AWS Bedrock AgentCore and other platforms. This allows you to share your agent with others and make it accessible from anywhere. Stand Agents provides a simple and powerful way to create and deploy agents, and integrating with local LLMs using Ollama allows you to have more control over the language model and its capabilities.

## Links:

- [Strand Agents Website](https://strandsagents.com)
- [Ollama Website](https://ollama.com/)

## Quick Start

- `source .venv/bin/activate`
- `pip install -r requirements.txt`
- `python -u agent.py`

## Getting Started Locally

- Install Ollama: https://ollama.com/docs/installation
- Download a model that supports the `chat` API, such as `ollama pull ollama/qwen3:8b` for Mac Pros with Apple Silicon with at least 16GB of RAM, or `ollama pull ollama/qwen3:4b` for other machines with less.
- Update the model name in `agent.py` to match the model you downloaded, e.g. `ollama/qwen3:8b` or `ollama/qwen3:4b`.

## Running the Agent

- Run the agent with `python -u agent.py`. The `-u` flag ensures that the output is unbuffered, allowing you to see the agent's responses in real-time.
