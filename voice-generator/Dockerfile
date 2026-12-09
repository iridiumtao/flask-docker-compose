FROM python:3.13-slim-bookworm

WORKDIR /voice

ADD . /voice

RUN pip install -r requirements.txt

CMD ["python", "voice-generating-server.py"]