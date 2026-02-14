# Technical Stack

## Language & Runtime

- Python 3 for AWS Lambda
- Python standard library only (no external dependencies)

## APIs & Services

- Alpha Vantage API for real-time US stock market data
- Simulated paper trading (orders stored in memory)
- AWS Lambda for serverless execution
- No SageMaker

## Deployment

Manual deployment as a single Lambda function.

## Architecture Constraints

- Single file implementation
- Uses only Python stdlib (os, json, urllib, datetime)
- Stateless Lambda handler
- In-memory order simulation (production should use DynamoDB)
