Route | HTTP Method | Description
-- | -- | --
/ | GET | Serves the index.html file from the static_folder directory.
/<path:path> | GET | Serves the specified file or directory from the static_folder directory.
/health-check | GET | Returns the health status of the server.
/node/activate | POST | Activates the node and updates its status.
/node/deactivate | POST | Deactivates the node and updates its status.
/active-apps | GET | Returns the list of active apps and their statuses.
/active-apps/toggle?title=xxx&status=yyy | POST | Toggles the active status of the specified app and updates the active-apps.json file. Returns the updated status of the app.

`active-apps.json` is the list of loaded services on the server. The following is the format for json. 
```
{
    "Visual Studio in Browser": {
        "description": "Run a visual studio instance on your cluster network!",
        "github": "https://github.com/example",
        "status": true,
        "logs": "Empty",
        "version": "1.0",
        "type": "enum",
        "endpoint/url": "String",
        "mounts": [
            "List of paths to be mounted"
        ],
        "httpPort": "port used by HTTP of service (usually 80/443)"
    }
}
```

