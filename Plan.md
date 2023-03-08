(): optional goal

# Components
## Desktop App
- Downloads Ubuntu ISO
- Discovers USB Drives*
- (Formats/Partitions USB Drive as Fat32*)
- (Extracts ISO onto USB)
- Records user VPN authentication secret(s)
- Insert secret information (rn: just Tailscale VPN secrets) onto USB
- Inserts Autoinstall files onto USB

*See [Building a Ubuntu Autoinstall USB](https://github.com/ehharvey/conglobo/wiki/Building-a-Ubuntu-Autoinstall-USB)

## Autoinstall Mechanism
- Installs Ubuntu onto Node
- Configures VPN onto Node
- Configures Kubernetes onto Node
- Configures Kubernetes persistent volumes onto Kubernetes
- Configures Management App
- (Configures database (Minio? SQL?) onto Kubernetes)

## Management App
- Runs on Node Kubernetes Cluster
- Adds "Services": other applications that run on Kubernetes cluster
- Removes Services
- Configures proxy to Services
- (Provides backups via download)
- (Adds "Nodes": other nodes that will join the cluster)
- (Removes Nodes)

## Services
Services run on Nodes (via Kubernetes)

### Machine Learning Web App
- Performs basic machine learning (e.g., NLP)
- Receives data via upload
- Displays data (e.g., cosine similarity)
- (Provides data via download)

### VS Code in a browser
- Provides VS Code via [code-server](https://hub.docker.com/r/linuxserver/code-server)
- (Allows for pre-configuration, e.g., SSH key for GitHub, preinstall extensions, download code)

### Storage
- Allows file upload
- Allows file download
- Can it be provided via syncthing?

## Submission
- 2 mins long video
- Accompanying form

# Roadmap
## Due March 18
### Desktop App
- All required functionality

### Autoinstall Mechanism
- All required functionality

### Management App
- All required functionality

### Services
- VS Code in a browser

## Due March 25
### Services
- Machine Learning App
- Storage

### Submission
- Video