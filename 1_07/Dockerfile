FROM ubuntu:24.04

RUN apt-get -y update && \
    apt-get install -y curl

COPY script.sh .

CMD ["./script.sh"]
