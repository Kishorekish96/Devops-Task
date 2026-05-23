# Stage 1: Builder
FROM python:3.12-slim AS builder

WORKDIR /app

# Copy requirements first (better layer caching)
COPY app/requirements.txt .
COPY app/ .

# Install dependencies
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# Copy source code
COPY app/ .


# Stage 2: Runtime
FROM python:3.12-slim

WORKDIR /app

# Copy installed packages
COPY --from=builder /install /usr/local

# Copy application source
COPY app/ .

EXPOSE 5000

CMD ["python", "app.py"]