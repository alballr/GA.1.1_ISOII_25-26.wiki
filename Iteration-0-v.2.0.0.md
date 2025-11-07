# **UCLM’s Library Management System📚**
## Introduction
The library of the University of Castilla-La Mancha has requested the creation of a complete management system to streamline the administration of its resources, services, and daily activities. The system should promote effective interaction between user types, automate major processes, and offer tools for analysis and monitoring to enhance service quality over time:

-Administration of library's resources, services and activities.

-Interaction among different user categories.

-Automate key processes.

-Provide analytical and monitoring tools to support continuous service improvement.

-Interoperability with other institutional systems(University's SSO, student and faculty management systems).

-Must adopt a client-server architecture(due to the user's interaction with the system). This involves developing applications for desktop OS(any), mobile platforms(any) and web-based.

-User categories to identify(each user category has specific funcionalities): students, faculty and research staff, library staff, system admins.

The **Unified Development Process (UDP)** will serve as the development methodology. This approach allows us to structure the work into clear, iterative stages focused on continuous improvement and risk management. We follow the following steps:
1. **Identify the functional requirements (FR).**
2. **Map FR to Use Cases.**
3. **Select the priority of the Use Cases.**
4. **Planning the iterations.**
5. **Estimate overall project cost, detailed schedule and completion timeline.**

## 1.Identify the functional requirements

From the whole set of functional requirements stablished in the theoretical work we decided to work on this set of 14 requirements. We kept the FR with more priority except the ones related with faculty and researches, which we believed were by far very different from the general functionalities of the Library Management. As well we decided not to implement the requirements related with the university systems, like the requirements related to materials connected to courses. Therefore this is the list of resulting functional requirements. 

**Basic Users ( Students and faculty researchers) **

- **FR1:** Search and browse the bibliographic catalog (books, journals, theses, digital resources) in general.  

- **FR3:** Reserve and renew loans of library materials.  

- **FR4:** Access electronic resources (databases, e-books, etc.) with appropriate rights management.  

- **FR5:** Manage loan history.  

- **FR8:** Request the use of physical spaces such as meeting rooms or study areas.  

- **FR9:** Request the use and loan of specific hardware (e.g., laptops, desktop computers, tablets).  

**For Library Staff**

- **FR18:** Create, update, and delete library user accounts.  

- **FR19:** Create, update, and delete bibliographic records.  

- **FR20:** Manage loans and returns.  

- **FR21:** Control reservations and renewals.  

- **FR22:** Maintain inventory and track physical materials.  

**For System Administrators**

- **FR24:** Configure system parameters (loan policies, schedules, etc.). 

- **FR25:** Manage roles and permissions.  

- **FR29:** Manage system updates.

## 2. Map FR to Use Cases.
**Client application**
| Use Case | Functionality | Priority |
| -- | -- | -- |
| CUC1 | Search and browse the bibliographic catalog in general | 1 |
| CUC3 | Reserve and renew loans of library materials | 1 |
| CUC4 | Access electronic resources with appropriate rights management | 1 |
| CUC5 | Manage loan history | 2 |
| CUC8 | Request the use of physical spaces such as meeting rooms or study areas | 1 |
| CUC9 | Request the use and loan of specific hardware | 1 |
| CUC18 | Create, update, and delete library user accounts | 1 |
| CUC19 | Create, update, and delete bibliographic records | 1 |
| CUC20 | Manage loans and returns | 1 |
| CUC21 | Control reservations and renewals | 1 |
| CUC22 | Maintain inventory and track physical materials | 2 |
| CUC24 | Configure system parameters(doubt) | 1 |
| CUC25 | Manage roles and permissions | 1 |
| CUC29 | Manage system updates | 2 |

**Server application**
| Use Case | Functionality | Priority |
| -- | -- | -- |
| SUC1 | Search and browse the bibliographic catalog in general | 1 |
| SUC3 | Reserve and renew loans of library materials | 1 |
| SUC4 | Access electronic resources with appropriate rights management | 1 |
| SUC5 | Manage loan history | 2 |
| SUC8 | Request the use of physical spaces such as meeting rooms or study areas | 1 |
| SUC9 | Request the use and loan of specific hardware | 1 |
| SUC18 | Create, update, and delete library user accounts | 1 |
| SUC19 | Create, update, and delete bibliographic records | 1 |
| SUC20 | Manage loans and returns | 1 |
| SUC21 | Control reservations and renewals | 1 |
| SUC22 | Maintain inventory and track physical materials | 2 |
| SUC24 | Configure system parameters(doubt) | 1 |
| SUC25 | Manage roles and permissions | 1 |
| SUC29 | Manage system updates | 2 |


The assignation of priorities followed this criteria:

**PRIORITIES** 
- Priority 1: Fundamental to the operation of the system. They represent the baseline functionality required for the system to perform its primary objectives and must be implemented in the initial development phase. 
- Priority 2: These use cases provide significant functionality that enhances the value and usability of the system. They are important to meet the goals of the project and user expectations 
- Priority 3: Contribute to the completeness of the system but not critical to the operation. They add relevant features to improve but can be scheduled later. 
- Priority 4: Supplementary features that are mostly statistic or analytic components

### Use Case Diagram
<img width="861" height="701" alt="image" src="https://github.com/user-attachments/assets/ad1964ff-e929-4695-8203-9c069eb59ce8" />

## 3. Planning the iterations.
Two uses cases (the SUC and CUC of the same FR) will be mapped to into one iteration.

| Iteration | Use Case |
|------------|-----------|
| it1 | CUC18, SUC18 |
| it2 | CUC19, SUC19 |
| it3 | CUC20, SUC20 |
| it4 | CUC22, SUC22 |
| it5 | CUC1, SUC1 |
| it6 | CUC21, SUC21 |
| it7 | CUC25, SUC25 |
| it8 | CUC5, SUC5 |
| it9 | CUC4, SUC4 |
| it10 | CUC3, SUC3 |
| it11 | CUC8, SUC8 |
| it12 | CUC9, SUC9 |
| it13 | CUC24, SUC24 |
| it14 | CUC29, SUC29 |

## 4. Proyect agenda

**Inception phase** 

The inception will consist of only one iteration It0 with a general cost of 1000€ consisting on the planification of the rest of the phases as well as the deadlines of the project. 

**Elaboration phase**

For this phase we will construct the project architecture baseline implementing the most critical use cases. We decided that these ones were the use cases with priority 1. 
| it1 | it2 | it3 | it4 | it5 |
|------|------|------|------|------|
| CUC18 | CUC19 | CUC20 | CUC22 | CUC1 |
| SUC18 | SUC19 | SUC20 | SUC22 | SUC1 |

**Construction phase**

In this phase we will work on the rest of the functional requirements, resulting in the following iterations: 
| it6 | it7 | it8 | it9 | it10 | it11 | it12 | it13 | it14 |
|------|------|------|------|------|------|------|------|------|
| CUC21 | CUC25 | CUC5 | CUC4 | CUC3 | CUC8 | CUC9 | CUC24 | CUC29 |
| SUC21 | SUC25 | SUC5 | SUC4 | SUC3 | SUC8 | SUC9 | SUC24 | SUC29 |

**Transition phase** 
Finally the transition phase will consist in 2 iterations: the alpha release and beta release, with the final deployment of the system after those. This phase will have a fixed cost of 2000€

## Components design

As we are working with Maven the project will be structured in modules,with one component implemented inside each module. For that, the name of the components that are going to be implemented will have the next names:


Iteration | Use Case | Component Name
-- | -- | --
it1 | CUC18 | ClientUserManagement
it1 | SUC18 | ServerUserManagement
it2 | CUC19 | ClientBibliographicRecord
it2 | SUC19 | ServerBibliographicRecord
it3 | CUC20 | ClientLoanManagement
it3 | SUC20 | ServerLoanManagement
it4 | CUC22 | ClientInventoryTracking
it4 | SUC22 | ServerInventoryTracking
it5 | CUC1 | ClientCatalogBrowsing
it5 | SUC1 | ServerCatalogBrowsing
it6 | CUC21 | ClientReservationControl
it6 | SUC21 | ServerReservationControl
it7 | CUC25 | ClientAccessControl
it7 | SUC25 | ServerAccessControl
it8 | CUC5 | ClientLoanHistory
it8 | SUC5 | ServerLoanHistory
it9 | CUC4 | ClientDigitalAccess
it9 | SUC4 | ServerDigitalAccess
it10 | CUC3 | ClientLoanReservation
it10 | SUC3 | ServerLoanReservation
it11 | CUC8 | ClientSpaceReservation
it11 | SUC8 | ServerSpaceReservation
it12 | CUC9 | ClientHardwareLoan
it12 | SUC9 | ServerHardwareLoan
it13 | CUC24 | ClientSystemConfiguration
it13 | SUC24 | ServerSystemConfiguration
it14 | CUC29 | ClientSystemUpdate
it14 | SUC29 | ServerSystemUpdate


### Work assignments
For correctly approaching this project we decided to separate in three teams coding them with colors: red, yellow and green. Each team will work in parallel 1 iteration per week. The members of each team will be:
- Red: Lucia & Irem
- Yellow: Alícia & Álvaro
- Green: Hiba & Kobry

Alba as the coordinator of the team will be responsible of revising periodically the work of the team as well as the Configuration Control Board of the project, intervening in the iterations if necessary.
Each employee will be assigned an 8-hour workday, Monday through Friday. Weekly meetings will be included in this workday.
Workers will be paid for the discipline they are currently working in for their iteration, with the following costs and salary:

Discipline | Cost | Salary
|---|---|---|
Requirements | 100 € | 65 €
Analysis | 60 € | 45 €
Design | 50 € | 30 €
Implementation | 25 € | 15 €
Testing | 15 € | 7'5 €
Reunion |25 € |20 €

For getting the final cost of the project we created this [excel](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc.aspx?sourcedoc=%7B34e6c3af-5449-4e47-95c8-bbc144a09850%7D&action=edit&wdprevioussession=6c3f304c-e8b2-8f17-c8f0-6b4cf4fae4ea&wdenableroaming=1&wdlcid=es&wdorigin=Other&wdredirectionreason=Force_SingleStepBoot&wdinitialsession=e5b5e548-c566-590a-2928-c4fb39e4e274&wdrldsc=3&wdrldc=1&wdrldr=ContinueInExcel) table with the hours of RADIT for each iteration, getting the following result:
- Total hours: 1028
- Total cost: 37.500 €

For the imputation table we decided to take into account the real hours applied to the project and not the simulated ones for better understanding of our workload. This can be found in the following [link](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7B4008ce03-1082-43f9-9113-738147f33940%7D&wdOrigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1762523578418&web=1)

### Project Calendar
This will be the calendar we will follow for the project, starting Elaboration phase on 10/11/2025 and finishing with the last release on 19/12/25.

<img width="1102" height="608" alt="image" src="https://github.com/user-attachments/assets/dd2f58aa-9611-43b9-a42a-7eec0c4050f3" />

This is another version of the same calendar:

<img width="1090" height="579" alt="image" src="https://github.com/user-attachments/assets/987b9285-b98d-4340-96a9-06bb38bed0b9" />
<img width="1089" height="216" alt="image" src="https://github.com/user-attachments/assets/35f23386-32b9-4c4c-9ca9-d006b17570bf" />

Bot versions can be accessed with higher quality in the following links: [calendar 1](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7B5781e5e5-cc0e-4251-b894-5b0cbecb260e%7D&wdOrigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1762522645907&web=1) [calendar 2](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7Bb243e2b8-c327-4f1f-a774-fa73ee7099ad%7D&wdOrigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1762522633240&web=1)