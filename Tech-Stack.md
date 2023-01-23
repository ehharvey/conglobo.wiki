
# Rough Architecture
## Diagram
![image](https://user-images.githubusercontent.com/36806437/212771470-4fe281e7-f4df-4563-b38d-c9c065b9a1a2.png)

## Discussion
We are exploring an architecture that centres around the users' web browsers. This architecture would simplify operation and security.

Users will use an ISO (retrieved from the web app) to install a customized Linux distribution to their computer. They would then access their computer (e.g., Node) from the web app.

This means that the web app must be able to connect to users' machines. We are currently thinking of using a VPN service. WireGuard is a modern VPN protocol that we can use. There are several services that build upon WireGuard (essentially automating its deployment). See the Networking section for more details. Put together, we are thinking of using a WireGuard-based solution, meaning that our web app must be able to communicate via this protocol.

# Frontend
## Summary
Our app will have a front-end that is web-accessible.

## Options
* Flutter
* React

### Flutter
* :+1: Google-centric
* :-1: Seems difficult to use Wasm. Web performance seems lacking: https://www.reddit.com/r/FlutterDev/comments/vx3r0b/when_will_flutter_web_be_ready/

### React
* :+1: Wasm
* :+1: Good performance on web
* :-1: Not Google

# Node OS
## Summary
Users' Nodes will run a Linux-based OS.

## Considerations
* Immutability: Some Linux distros are designed to be [immutable](https://github.com/castrojo/awesome-immutable)
* Performance
* Software selection: Not very critical, however, some distros will support our software choice better than others. For example, Ubuntu will work well with MicroK8s

## Options
* Ubuntu
* AlmaLinux (RHEL clone)
* Container-based OS

# Node Networking Provider
## Summary
Users' Nodes will need to connect, both to our service, and to other Nodes belonging to the same user. All options build off [WireGuard](https://www.wireguard.com/).

## Options
* TailScale
    * Automated WireGuard management to created **mesh networks** between devices that have WireGuard installed.
    * [NPM Package](https://www.npmjs.com/package/@tailscale/connect) that launches a TailScale client in a web browser
* NetMaker
    * Similar to TailScale. However, it is completely self-managed. Offers more advanced software-defined networking.

# Also see
* https://kairos.io/docs/
* https://github.com/cedrickchee/awesome-wireguard