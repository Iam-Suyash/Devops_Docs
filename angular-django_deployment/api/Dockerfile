# Use Python base image
FROM python:3.10-slim

# Set working directory
WORKDIR /app

# Copy requirements and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the Django project
COPY . .

# Expose port 8091
EXPOSE 8091

# Run Django’s built-in server (for development only)
# CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
# For production, consider using Gunicorn or another WSGI server
CMD ["gunicorn", "myproject.wsgi:application", "--bind", "0.0.0.0:8000"]    