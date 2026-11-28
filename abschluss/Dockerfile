FROM golang:1.22-alpine AS finale
WORKDIR /test 
COPY main.go . 
RUN go build -o backend main.go 



FROM alpine:latest


RUN adduser -D geil 

WORKDIR /test 
COPY --from=finale /test/backend /test/backend 
USER geil 

ENTRYPOINT ["./backend"]
