FROM python:3.8.13-alpine

WORKDIR /app
ARG FOLAN
RUN echo $FOLAN
RUN echo $FOLAN > ./f.txt
RUN echo '<h1>Hello from Python server. This is test</h1>' > index.html

EXPOSE 8000
CMD ["python", "-m", "http.server", "8000", "--bind", "0.0.0.0"]
