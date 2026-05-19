# Multi-Agent AI Assistant Workflow

An AI-powered multi-agent workflow built using n8n to automate communication, content generation, and task handling through Telegram and AI agents.

## Project Overview

This workflow receives user requests through Telegram and intelligently processes both text and voice inputs. Voice messages are automatically transcribed and routed to an AI Agent that uses multiple specialized tools and agents to generate responses and perform actions.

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
- Content Agent
- Gmail Integration
- Calendar Integration
- Contact Agent
- Calculator Tool
- Thinking / Reasoning Module

## Tech Stack

- n8n
- OpenAI API
- Telegram API
- AI Agents
- REST APIs
- Workflow Automation

## Business Impact

- Reduces repetitive manual tasks
- Supports real-time interaction
- Improves workflow efficiency
- Automates communication processes
- Enables scalable AI-driven operations

## Future Enhancements

- Multi-language support
- Additional AI agents
- CRM integration
- Analytics dashboard
- Advanced memory handling