<img src='https://g.gravizo.com/svg?
@startuml;

actor User;
participant "Security Client" as SecClient;
participant "Registration Client Factory" as Factory;
participant "Registration Client" as RegClient;


User -> SecClient: Instantiate Security Client;
activate SecClient;
SecClient -> User: Return an instance of Security Client
deactivate SecClient;

User -> Factory: Create Registration Client from SecClient;
activate Factory;

Factory -> User: Create Request;
activate B;

B -> C: DoWork;
activate C;

C --> B: WorkDone;
destroy C;

B --> A: Request Created;
deactivate B;

A --> User: Done;
deactivate A;

@enduml
'>
