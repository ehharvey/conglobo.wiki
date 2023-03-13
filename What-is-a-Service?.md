A service is a software application loaded, disabled, or enabled. The system can activate or reactive services from running on the cluster. The services will have a unique title (That is used for identification) and a description. [Expand on what else the services have]. 

|   Service  |
| :--------------: |
|   + title:String (Unique) |
|   + description:String |
|   + enabled/disabled: bool
|   + mounts: List of paths to be mounted |
|   + httpPort: port used by HTTP of service (usually 80/443) |

The backend API will need to track volumes that will fulfill mounts. https://docs.docker.com/storage/volumes/



---------------------------------------------------------------------------------------------------------------------------------------------
From a backend perspective, these are the attributes that are primarily needed: 

|   Service  |
| :--------------: |
|   + title: String (Unique) |
|   + description: String |
|   + status: enum | 
|   + logs: String |
|   + version: String |
|   + type: enum |
|   + endpoint/url: String |