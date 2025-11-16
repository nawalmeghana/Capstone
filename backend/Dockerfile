FROM python:3.10-slim

WORKDIR /app

RUN apt-get update && apt-get install -y ffmpeg poppler-utils tesseract-ocr && apt-get clean

COPY . /app

RUN pip install --upgrade pip
RUN pip install -r requirements.txt

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
