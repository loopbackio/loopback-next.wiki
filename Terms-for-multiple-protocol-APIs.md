# Use Case

Three APIs:

- credit card payment (gRPC for private network or REST/HTTPS for public network)
- order (REST/HTTPS for public network)
- health (REST/HTTP for private network)

# Parties involved

## Transport layer

- 0.0.0.0 https:473
- 127.0.0.1 http2:50051
- 127.0.0.1 http:8080