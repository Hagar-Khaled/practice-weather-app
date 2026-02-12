FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt ./
RUN pip3 install --no-cache-dir -r requirements.txt

COPY main.py ./

ENV PYTHONUNBUFFERED=1

EXPOSE 5000

CMD ["python3", "main.py"]
