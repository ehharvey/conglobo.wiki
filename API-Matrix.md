| API Route | Desc | Example |
|--------------|-----------|------------|
| GET /services | Returns all services offered and the current status of services on the cluster      | `GET /services HTTP/1.1 Host: localhost:5000 Content-Type: application/x-www-form-urlencoded`|
| POST /Services| Changes the current status of services offered  | `POST /services HTTP/1.1 Host: localhost:5000 Content-Type: application/x-www-form-urlencoded on=service1,service3&off=service2`|
| GET /health-check | Returns the current status of the device | `GET /health- check HTTP/1.1 Host: localhost:5000 Content-Type: application/x-www-form-urlencoded`