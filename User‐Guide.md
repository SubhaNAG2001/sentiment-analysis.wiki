# Usage Guide

This guide explains how to use the Sentiment Analysis Web Application, both through the web interface and programmatically via the API.

## Running the Application

### Development Mode

For development and testing, run the application using Flask's built-in server:

```bash
python app.py
```

This will start the application in debug mode, which provides detailed error messages and automatically reloads when code changes are detected.

### Production Mode

For production use, run the application using the Waitress WSGI server:

```bash
python run.py
```

This provides better performance and security for production environments.

## Web Interface

The web interface provides an easy way to analyze text sentiment without writing any code.

1. Open your web browser and navigate to `http://localhost:5000`
2. Enter the text you want to analyze in the provided text area
3. Click the "Analyze Sentiment" button
4. View the sentiment result and confidence score
5. Your recent analyses will be displayed in the history section at the bottom of the page

### Understanding the Results

- **Sentiment**: Can be Positive, Negative, or Neutral
- **Confidence**: The model's confidence in its prediction, expressed as a percentage
- **Color Coding**: 
  - Green background for positive sentiment
  - Red background for negative sentiment
  - Gray background for neutral sentiment

## Command Line Examples

### Using curl

You can use curl to test the API from the command line:

```bash
curl -X POST http://localhost:5000/api/sentiment \
  -H "Content-Type: application/json" \
  -d '{"text":"This is a great product, I love it!"}'
```

### Using Python

Here's how to use the API in a Python script:

```python
import requests
import json

url = "http://localhost:5000/api/sentiment"
data = {"text": "This is a great product, I love it!"}
headers = {"Content-Type": "application/json"}

response = requests.post(url, data=json.dumps(data), headers=headers)
result = response.json()
print(result)
```

## Configuration

You can modify the application settings by editing the `config.py` file:

- `DEBUG`: Set to `True` for development, `False` for production
- `HOST`: The host address to bind to
- `PORT`: The port to listen on
- `API_RATE_LIMIT`: Maximum number of API requests per minute