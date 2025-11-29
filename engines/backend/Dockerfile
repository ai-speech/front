FROM python:3.11.9

WORKDIR /app

# Pull code from GitHub repo during build
RUN git clone https://github.com/yourorg/backend.git /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Code is mounted via bind mount, no need to COPY
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--reload"]
