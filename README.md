# AgentFlow AI – Multi-Agent Workflow Automation Platform

An AI-powered multi-agent workflow built using n8n, OpenAI, and Telegram to automate communication, content generation, and task handling through intelligent agents.

## Workflow Preview

![Workflow](workflow.png)

## Project Overview

This workflow receives user requests through Telegram and intelligently processes both text and voice inputs. Voice messages are automatically transcribed and routed to an AI Agent that coordinates multiple specialized tools and agents to perform actions and generate responses.

The goal of this workflow is to reduce manual effort and create scalable AI-driven automation.

## Features

- Telegram-based user interaction
- Supports both text and voice inputs
- Automatic voice transcription
- Multi-agent architecture
- AI-powered response generation
- Content generation support
- Gmail integration
- Calendar integration
- Contact management
- Built-in calculation support
- Intelligent task routing

## Workflow Architecture

Telegram Trigger  
↓  
Input Type Detection (Text / Voice)  
↓  
Voice → File Processing → Audio Transcription  
Text → Direct Processing  
↓  
Data Formatting  
↓  
AI Agent  
↓  
Specialized Tools & Agents  
↓  
Response Generation  
↓  
Telegram Response Delivery  

## Components Used

### Input Layer
- Telegram Trigger
- Switch Logic
- File Processing

### AI Layer
- OpenAI Chat Model
- AI Agent Controller

### Specialized Agents & Tools

**Content Agent**
- AI content generation

**Gmail Integration**
- Email automation and handling

**Calendar Tool**
- Schedule and task management

**Contact Agent**
- Contact-related actions

**Calculator Tool**
- Mathematical operations

**Thinking Module**
- Decision-making and reasoning support

## Tech Stack

- n8n
- OpenAI API
- Telegram API
- Python
- REST APIs
- Workflow Automation

## Project Structure

├── Multi_agent_workflow.json  
├── multiagent_workflow.png  
├── README.md  

## Example Use Cases

- Voice-to-text automation
- AI content generation
- Email automation
- Contact management
- Calendar scheduling
- Intelligent assistant workflows

## Business Impact

- Reduces repetitive manual work
- Improves workflow efficiency
- Enables real-time interaction
- Supports scalable AI operations
- Automates end-to-end processes

## Future Enhancements

- Multi-language support
- Additional AI agents
- CRM integration
- Analytics dashboard
- Advanced memory handling
