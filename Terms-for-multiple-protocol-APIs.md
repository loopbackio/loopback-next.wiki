# Use Case

Three APIs:

- credit card payment (gRPC for private network or REST/HTTPS for public network)
- order (REST/HTTPS for public network)
- health (REST/HTTP for private network)

# Parties involved

## Transports

- http
- https
- http2
- tcp
- ws
- wss

## Protocols

- REST
- jsonrpc
- gRPC
- thrift
- mqtt

## Bindings

- REST/HTTPS https://0.0.0.0:473
- gRPC 127.0.0.1 http2://127.0.0.1:50051
- REST/HTTP http://127.0.01:8080
- mqtt: tcp://localhost:1883
- mqtts: ssl://localhost:8883
- mqttws: ws://localhost:1884
- mqtwss: wss://localhost:8884