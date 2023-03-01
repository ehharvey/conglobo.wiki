| HTTP Method | Endpoint | Request Parameters | Request Body | Description | Response Status Code | Response Body |
| --- | --- | --- | --- | --- | --- | --- |
| GET | /health-check | N/A | N/A | Returns the health status of the node. | 200 | {"IP":"127.0.0.1","health": "Good", "status": true} |
| POST | /node/activate | N/A | N/A | Activates the node. | 200 | {"health": "Good", "status": true} |
| POST | /node/deactivate | N/A | N/A | Deactivates the node. | 200 | {"health": "Good", "status": false} |
| GET | /active-service | N/A | N/A | Returns a list of all active services and status. | 200 | {"service1": {"status": true}, "service2": {"status": false}} |
| POST | /active-service/toggle | title, status | N/A | Changes the active status of a service. | 200 | {"status": true} |
| POST | /active-service | N/A | {"title": "service_name"} | Adds a new service to the list of active services. | 201 | {"result": true} |
| DELETE | /active-service | title | N/A | Removes an active service from the list. | 200 | {"result": true} |
| GET | /services | N/A | N/A | Returns a list of all available services. | 200 | {"service1": {"title": "service1", "description": "description1"}, "service2": {"title": "service2", "description": "description2"}} |
| POST | /services | N/A | {"title": "service_name", "description": ""} | Adds a new service to the list of available services. | 201 | {"service_name": {"title": "service_name", "description": ""}} |
| DELETE | /services/[service_title] | N/A | N/A | Removes a service from the list of available services. | 200 | {"result": true} |

`active-services.json` is the list of loaded services on the server. The following is the format for json. 
```{
    "service1": {
        "status": true
    },
    "service2": {
        "status": false
    },
    "service3": {
        "status": false
    }
}
```

`services.json` is the list of services on the system that can be loaded (or activated) on the servers. 
```
{
    "service1": {
        "status": true
    },
    "service2": {
        "status": false
    },
    "service3": {
        "status": false
    }
}
```

