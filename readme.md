# AI Trading System

## Overview

This is an AI-powered trading analysis system built with Streamlit that combines multiple technical analysis strategies with LLM-powered agents to provide comprehensive market analysis and trading recommendations. The system leverages OpenAI's GPT models to analyze market data, sentiment, and technical indicators to generate trading signals and educational content for users.

The platform integrates multiple data sources (Yahoo Finance, Alpha Vantage, Tavily for news) and employs a multi-agent architecture where different AI agents specialize in specific aspects of trading analysis - from technical indicators to market sentiment and resistance analysis.

## MAIN Instructions
What I want is everyone to understand is how to use state, tools and powerpoint.

###  Create a Power Point on this project.  The powerpoint should be three pages.
#### The first page should be about you and why people should be interested in what you have to say.
#### The second page should be what problem you are trying to solve.
#### The third page should be the architecture to include the description of the agents, how they talk to each, what technology is being used and the flow.

### Change the csv database to use postgress.
### Add an agent that will feed in either a trading signal or risk signal agent to the supervisor and the complance officer and create a database table to store the decision for that agent.


## System Architecture

### Frontend Architecture
- **Streamlit-based web interface** for interactive trading analysis and visualization
- **Plotly integration** for real-time market data charting and technical indicator visualization

### Multi-Agent AI System
- **Trading Agents**: Specialized agents for each technical strategy (MACD, Bollinger Bands, Fibonacci, Fractal, Resistance)
- **Market Trend Agents**: Analyze trends across different timeframes (30d, 15d, 3d)
- **Sentiment Agents**: Process news data and social sentiment using external APIs
- **Supervisor Agent**: Makes final trading decisions by weighing inputs from all other agents

All agents use OpenAI's GPT-4o model for consistent, high-quality analysis with structured prompts and response parsing.


### Data Architecture
- **Multi-source data aggregation**: Yahoo Finance for primary data
- **Caching system**: 12-hour cache timeout to minimize API calls and improve performance
- **Rate limiting**: Built-in API call tracking to stay within provider limits
- **Data preprocessing**: Automatic calculation of technical indicators (MACD, RSI, Bollinger Bands, etc.)

### Concurrent Processing
- **ThreadPoolExecutor** for parallel data fetching and analysis across multiple timeframes and agents
- **Progress tracking** with tqdm for long-running operations
- **Efficient data pipeline** to handle multiple symbols and strategies simultaneously

## External Dependencies

### AI/ML Services
- **OpenAI GPT-4o**: Primary LLM for all trading analysis and decision-making agents
- **LangChain**: Framework for LLM integration and conversation management

### Market Data Providers
- **Yahoo Finance (yfinance)**: Primary source for historical and real-time market data

### News and Sentiment
- **Tavily API**: Real-time news aggregation and search for sentiment analysis
- **News domain filtering**: Focuses on reputable financial news sources (Reuters, Bloomberg, SeekingAlpha)

### Database
- **PostgreSQL**: Primary database for storing trading signals, portfolio data, watchlist, and user progress


### Development and UI
- **Streamlit**: Web application framework for interactive dashboards
- **Plotly**: Advanced charting and visualization library
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing for technical indicator calculations
- **tqdm**: Progress bars for better user experience during data processing

### Infrastructure
- **Environment variables**: Secure configuration management for API keys and database credentials
- **Error handling**: Graceful fallbacks when external services are unavailable
- **Caching mechanisms**: Reduces external API dependency and improves response times