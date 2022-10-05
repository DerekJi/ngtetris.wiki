> Install the chrome extension [Markdown Diagrams](https://chrome.google.com/webstore/detail/markdown-diagrams/pmoglnmodacnbbofbgcagndelmgaclel/related?hl=en) to view the `plantuml` diagrams below.

## Finite State Machine
```plantuml
@startuml

[*] -[#blue,bold]-> NOT_STARTED
NOT_STARTED -left-> NOT_STARTED: Tick
NOT_STARTED -[#blue,bold]-> READY: SetReady

READY -[#blue,bold]down-> STARTED: Start/Pause
  STARTED -[#gray]-> PAUSED: Start/Pause
  PAUSED -[#gray]-> STARTED: Start/Pause
STARTED -[#blue,bold]-> COMPLETE: Down/Tick/Drop

STARTED -up-> STARTED: LEFT, RIGHT, ROTATE, DOWN, DROP, Tick

STARTED -[#DD33AA]left-> NOT_STARTED: Reset
PAUSED -[#DD33AA]-> NOT_STARTED: Reset
COMPLETE -[#DD33AA]-> NOT_STARTED: Reset

COMPLETE -[#blue,bold]left-> [*]
COMPLETE: Game over

@enduml
```