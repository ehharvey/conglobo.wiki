![ZP6z2W8n48JxVOh5IWjVm4hn6Wj5FBHVBiiHpC-Hx2aYlhlhpoaU8gP8CJEPV33JB9IazGv0h3Z6DLLxgXd7kCsCSzAhi5GdyW2Gk18AjSRAKnRsU0RKyvO7gsWObnIqmdEGmJE1E9mPWpTtr0aRzl70dzhEyl6kODbwJ-dqnIbOoBhyS2xtkqzHSZhOwWV8C_3PFczJqcXdvZxfrqVTLtzHITiyc7f8HJm65ydWRhrwrI-2RkESDkUzn0P](https://user-images.githubusercontent.com/36806437/216154530-7c3795e0-316a-417d-9261-8ef4a4b9e53c.svg)

# Use cases not drawn (to discuss or just not added yet)
## Service management
* Start Service
* Stop Service

# Details
## Node Management
### Add Node
#### Steps
1. Select add node
2. Enter node details (name)
3. Retrieve ISO (boot machine up separately)

### View Node Summary
#### Steps
1. Select node summary
2. See list of nodes (+ summary information like CPU usage + other information)


## Service Management
### Add Service
#### Steps
1. Select add service
2. Choose (search?) service to add
3. Confirm selection

### View Service Details
#### Steps
1. Select view service
2. View current service information (summary style)


# PlantUML
```
@startuml

title Package - Use Case Diagram


rectangle System {
    rectangle "Node Management" {
      (Add Node)
      (Remove Node)
      (View Node Summary)
      (View Node Details)
    }
    
    rectangle "Service Management" {
      (Add Service)
      (View Current Services)
      (Remove Service)
      (View Service Details)
    }
    
    rectangle "Setup Managment" {
      (Download VPN)
      (Install Desktop App)
    }
}

:User: 



@enduml
```