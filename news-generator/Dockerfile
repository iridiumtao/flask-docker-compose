FROM python:3.13-slim-bookworm

WORKDIR /news

ADD . /news

RUN pip install -r requirements.txt

CMD ["python", "news-generating-server.py"]