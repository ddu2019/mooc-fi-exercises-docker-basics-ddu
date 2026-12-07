FROM ubuntu:24.04

# Install pre-requisites
RUN apt-get update -y && \
    apt-get install -y curl

# Install NodeJS
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash && \
    apt-get install -y nodejs

# Copy code to app folder
RUN mkdir /app
COPY . /app
WORKDIR /app

# Install npm packages, build
RUN npm install && npm run build
RUN npm install -g serve

# Serve
EXPOSE 5001
ENTRYPOINT ["serve"]
CMD ["-s", "-l", "5001","build"]
