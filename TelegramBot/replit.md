# Overview

This is a Telegram marketing bot built in Python that sends promotional messages with payment links to users. The bot responds to the `/start` command by displaying a marketing message in Portuguese along with an inline keyboard button that redirects users to a payment processor URL. The bot is designed for adult content marketing with comprehensive logging, error handling, and secure token management.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Bot Framework
The application uses the `python-telegram-bot` library (version 13.15) to interact with the Telegram Bot API. The architecture follows a modular design with separated concerns:

- **Main Bot Module (bot.py)**: Entry point that initializes the bot, sets up handlers, and starts polling
- **Handlers Module (handlers.py)**: Contains all message handlers and callback functions for bot interactions
- **Configuration Module (config.py)**: Centralizes all bot settings, messages, and URLs

## Handler Pattern
The bot implements a handler-based architecture where different types of user interactions are processed by dedicated handler functions:
- `start_handler`: Processes the `/start` command and sends marketing messages
- `button_handler`: Handles inline keyboard button interactions for analytics
- `error_handler`: Provides centralized error handling and logging

## Message Flow
1. User sends `/start` command
2. Bot responds with a pre-configured marketing message in Portuguese
3. Inline keyboard with purchase button is displayed
4. Button redirects to external payment processor URL
5. All interactions are logged for analytics

## Security and Configuration
- Bot token is managed through environment variables for security
- Configuration is centralized in a dedicated module
- Input validation and error handling prevent API failures
- Comprehensive logging tracks user interactions and system errors

## Internationalization
The bot is specifically designed for Portuguese-speaking users with localized messages and emoji usage for enhanced user engagement.

# External Dependencies

## Telegram Bot API
- **Service**: Telegram Bot API via `python-telegram-bot` library
- **Purpose**: Core bot functionality including message sending, inline keyboards, and user interaction handling
- **Integration**: Direct API calls through the python-telegram-bot wrapper

## Payment Processor
- **Service**: PepperPay (go.pepperpay.com.br)
- **Purpose**: Handles payment processing for digital content purchases
- **Integration**: External redirect URL for payment completion

## Environment Variables
- **BOT_TOKEN**: Telegram bot authentication token required for API access
- **Configuration**: Secure token management through environment variables rather than hardcoded values

## Python Runtime Dependencies
- **python-telegram-bot==13.15**: Primary framework for Telegram bot development
- **logging**: Built-in Python module for comprehensive application logging
- **os**: Built-in Python module for environment variable access