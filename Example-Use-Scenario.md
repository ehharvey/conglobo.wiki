System = This project
User = Typical PERSON using System

1. User creates an account on System website; logs in
2. User selects 'Add Node'
3. User downloads ISO (User burns ISO using another program)
4. User boots off ISO on a separate computer 
    
    a. System discovers system (specs, DISKS)

    b. System installs itself (single disk, raid?)

    c. System registers/configures itself (Kubernetes, VPN, etc.)

5. User sees Node entry on System website
6. User selects 'WordPress' software to install
7. System launches preconfigured Kubernetes deployment (Kustomize?)

# CloudFlare
8. User selects 'CloudFlare' option for WordPress installation (entering API key for CloudFlare account)
9. System configures, launches `cloudflared` on User's computer

# Multi-node
10. [steps 2-5 repeated]