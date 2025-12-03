# Version control table

This is a table added to facilitate the traceability of the different versions of the components as well as the functional requirement implemented in each version.
|Component | Version | Functional Requirements|
| -- | -- | -- |
|bibliographicCatalog |0.0.0 | FR19 |
| | 0.1.0 | FR1 |
| | 0.2.0 | FR4|
|loanManagement | 0.0.0 | FR20 |
| | 0.1.0| FR5 |
| | 0.2.0| FR3 |
| reservationManagement| 0.0.0 | FR22 |
| | 0.1.0 | FR21 |
| | 0.2.0 | FR8 |
| | 0.3.0 | FR9 |
| systemManagement | 0.0.0 | FR25
|  | 0.1.0 | FR24
|  | 0.2.0 | FR29
| security | 0.0.0 | FR0

# Rules for component versions

### Patch number
The patch number is **increased by one in each commit that affects the functionality of the component**. That means if u make an initial commit regarding implementation (so you increased by 1 this number) but then realized u need to change or fix something then you increase it also in that commit

### Minor version
The minor version is **increased in each functional requirement that is implemented** (so for our group in each iteration)
It will also be incremented after beta and alpha release.

### Major version
This will be increased after all the functional requirements associated with construction are implemented

