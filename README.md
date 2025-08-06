# API Test Server

A lightweight test server for API development, built with **FastAPI**.

## Requirements

- Python **3.11**
- `virtualenvwrapper` or `venv` for virtual environments

## Installation

### Using `virtualenvwrapper`

```bash
mkvirtualenv -p $(which python3.11) apitest
pip install -r requirements.txt
```

### Or using built-in venv

```bash
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Running the Server

```bash
python main.py
```
By default, the server will be available at:

```
http://127.0.0.1:8000
```

## API Documentation

FastAPI provides two interactive documentation UIs:
	•	Swagger UI: /docs
	•	ReDoc: /redoc
