# Use Case
![VP2z2iCm38HtFON7zXKo9THpXuPs5_4H379IR2KbXBnxtLzeQAlXG1ztab2PbACEGOZKgy0S4yoEirZFRUH0L6GK2qCKqIXtRJRDP7AjUsCsbNFxtc7xwayUbnkeXn0uJcz-GEX7VBLQA7j93xxSzS-s6d7qJGwTfPy2ElsOLuay3MbzWOL0yIE-q49KedFvCLS0](https://user-images.githubusercontent.com/36806437/215305280-293d5b1d-c44f-4735-a484-983c034fe3d5.svg)


```
@startuml

title Use Case Diagram

:User: 

rectangle {
  (ViewSystemStatus)

  rectangle "Node Management" {
    (AddNode)
    (ViewNodeSummary)
    (RemoveNode)
    (ViewNodeInformation)
  }
  
  rectangle "Service Management" {
    (AddServiceDeployment)
    (ViewAllServicesSummary)
    (DeleteServiceDeployment)
    (ViewServiceInformation)
  }
}

@enduml
```