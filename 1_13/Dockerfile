FROM golang:1.16

# Get project source code
RUN mkdir /app
WORKDIR /app
COPY . .

# Set environment variables
ENV PORT=8080

# Build project
RUN go build

CMD ["/app/server"]

