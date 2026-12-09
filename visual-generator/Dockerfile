FROM python:3.13-slim-bookworm

WORKDIR /visual

ADD . /visual

RUN pip install -r requirements.txt

CMD ["python", "visual-generating-server.py"]