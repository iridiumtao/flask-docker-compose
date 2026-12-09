FROM python:3.13-slim-bookworm

WORKDIR /vtn

ADD . /vtn

RUN pip install -r requirements.txt

CMD ["python", "virtual-to-news-server.py"]