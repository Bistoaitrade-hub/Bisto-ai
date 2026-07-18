# Bisto AI - Intelligent Trading Platform

A comprehensive AI-powered trading platform combining machine learning, real-time data analysis, and automated trading strategies.

## Features

- 🤖 **AI-Driven Trading**: ML models for price prediction and market analysis
- 📊 **Real-Time Data**: Live market data integration
- 💹 **Portfolio Management**: Track and manage multiple asset portfolios
- 🔄 **Automated Trading**: Execute strategies with configurable rules
- 📈 **Technical Analysis**: Multiple indicators and charting tools
- 🛡️ **Risk Management**: Stop-loss, take-profit, and position sizing
- 📱 **REST API**: Full API for integration
- 🔐 **Security**: Encrypted credentials and secure data handling

## Tech Stack

- **Backend**: Python (FastAPI, Django)
- **AI/ML**: TensorFlow, scikit-learn, XGBoost
- **Data**: PostgreSQL, Redis
- **Frontend**: React, TypeScript
- **Deployment**: Docker, Kubernetes

## Quick Start

### Prerequisites
- Python 3.9+
- Node.js 16+
- Docker
- PostgreSQL 12+

### Installation

```bash
# Clone the repository
git clone https://github.com/Bistoaitrade-hub/Bisto-ai.git
cd Bisto-ai

# Install backend dependencies
cd backend
pip install -r requirements.txt

# Install frontend dependencies
cd ../frontend
npm install

# Run with Docker
docker-compose up -d
```

## Project Structure

```
Bisto-ai/
├── backend/
│   ├── app/
│   │   ├── models/
│   │   ├── services/
│   │   ├── api/
│   │   └── core/
│   ├── ml/
│   │   ├── models/
│   │   └── predictors/
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── docker-compose.yml
└── README.md
```

## License

MIT
