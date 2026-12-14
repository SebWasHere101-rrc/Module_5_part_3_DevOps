
# Use official Python base image
FROM python:3.10-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Set work directory
WORKDIR /app

# Install dependencies
COPY requirements.txt /app/
RUN pip install --upgrade pip
RUN pip install -r requirements.txt

# Copy project
COPY . /app/

# Run the application as a non-root user
RUN useradd --create-home --uid 10001 appuser
USER appuser

# Expose port
EXPOSE 5000

# Run the application
CMD ["python", "app.py"]
