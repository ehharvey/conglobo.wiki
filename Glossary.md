* Tailscale
  * A mesh network VPN service.
    * Mesh VPNs typically work using WireGuard, a VPN protocol
    * They use a coordination server that facilitates direct connections between devices
    * Most modern VPN services create a virtualized ethernet adapter which is the VPN
    * Connections traditional protections like incoming firewalls and NAT
  * To use:
    * Install the client on any device that you want to join the network
    * That device will receive a static IP address on a new (virtualized) network interface
    * Other devices that have Tailscale installed can communicate with each other via their virtualized network interface
* Node: 
  * A device that the user installs this system onto
  * Can be a physical (baremetal) computer, a virtual machine, etc.
* System: This project
* User: Typical person using this system