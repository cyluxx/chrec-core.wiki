# Model

### Appendix: PlantUML
```
@startuml

title ChRec Core

skinparam componentStyle uml2

package model {
    class Project
    
    class Sequence
    
    abstract class Action
    
    abstract class BrowserAction
    
    abstract class HtmlElementAction
    
    abstract class ActionTestResult
    
    class BrowserActionTestResult
    
    class HtmlElementActionTestResult
    
    abstract class Locator
    
    class LocatorTestResult
    
    abstract class Browser
}

Project "1" --> "*" Sequence
Sequence "1" --> "*" Action
HtmlElementAction "1" --> "*" Locator
BrowserAction "1" --> "*" BrowserActionTestResult
HtmlElementAction "1" --> "*" HtmlElementActionTestResult
ActionTestResult "1" --> "1" Browser
Locator "1" --> "*" LocatorTestResult

Action <|-- HtmlElementAction
Action <|-- BrowserAction
ActionTestResult <|-- BrowserActionTestResult
ActionTestResult <|-- HtmlElementActionTestResult

@enduml
```