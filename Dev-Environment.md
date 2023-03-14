We use devcontainers, which requires VS Code and Docker.

# Docker-outside-of-docker
We have Docker enabled inside the devcontainer itself. This lets you run docker (including build, etc.) inside of VS Code. This is Docker "outside of" docker, meaning that it piggy backs off of the Host's docker engine (e.g., what you have running on Windows, Mac, etc.). So when you run a container within VS Code, you don't need to worry about port forwarding or anything. It should just work with port forwarding.