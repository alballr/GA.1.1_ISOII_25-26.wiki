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
| CUC0 | Log in and out with their credentials | 1 |
| CUC1 | Search and browse the bibliographic catalog in general | 1 |
| CUC3 | Reserve and renew loans of library materials | 1 |
| CUC4 | Access electronic resources with appropriate rights management | 2 |
| CUC5 | Manage loan history | 3 |
| CUC8 | Request the use of physical spaces such as meeting rooms or study areas | 2 |
| CUC9 | Request the use and loan of specific hardware | 2 |
| CUC18 | Create, update, and delete library user accounts | 1 |
| CUC19 | Create, update, and delete bibliographic records | 1 |
| CUC20 | Manage loans and returns | 1 |
| CUC21 | Control reservations and renewals | 2 |
| CUC22 | Maintain inventory and track physical materials | 1 |
| CUC24 | Configure system parameters | 2 |
| CUC25 | Manage roles and permissions | 2 |
| CUC29 | Manage system updates | 2 |

**Server application**
| Use Case | Functionality | Priority |
| -- | -- | -- |
| SUC0 | Log in and out with credentials | 1 |
| SUC1 | Search and browse the bibliographic catalog in general | 1 |
| SUC3 | Reserve and renew loans of library materials | 1 |
| SUC4 | Access electronic resources with appropriate rights management | 2 |
| SUC5 | Manage loan history | 3 |
| SUC8 | Request the use of physical spaces such as meeting rooms or study areas | 2 |
| SUC9 | Request the use and loan of specific hardware | 2 |
| SUC18 | Create, update, and delete library user accounts | 1 |
| SUC19 | Create, update, and delete bibliographic records | 1 |
| SUC20 | Manage loans and returns | 1 |
| SUC21 | Control reservations and renewals | 2 |
| SUC22 | Maintain inventory and track physical materials | 1 |
| SUC24 | Configure system parameters | 2 |
| SUC25 | Manage roles and permissions | 2 |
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
| it6 | CUC0, SUC0 |
| it7 | CUC21, SUC21 |
| it8 | CUC25, SUC25 |
| it9 | CUC4, SUC4 |
| it10 | CUC5, SUC5 |
| it11 | CUC24, SUC24 |
| it12 | CUC8, SUC8 |
| it13 | CUC9, SUC9 |
| it14 | CUC3, SUC3 |
| it15 | CUC29, SUC29 |

## 4. Proyect agenda

**Inception phase** 

The inception will consist of only one iteration It0 with a general cost of 1000€ consisting on the planification of the rest of the phases as well as the deadlines of the project. 

**Elaboration phase**

For this phase we will construct the project architecture baseline implementing the most critical use cases. We decided that these ones were the use cases with priority 1. 
| it1 | it2 | it3 | it4 | it5 | it6 |
|------|------|------|------|------| ------ |
| CUC18 | CUC19 | CUC20 | CUC22 | CUC1 | CUC0 |
| SUC18 | SUC19 | SUC20 | SUC22 | SUC1 | SUC0 |

**Construction phase**

In this phase we will work on the rest of the functional requirements, resulting in the following iterations: 
| it7 | it8| it9 | it10 | it11 | it12 | it13 | it14 | it15 |
|------|------|------|------|------|------|------|------|------|
| CUC21 | CUC25 | CUC4 | CUC5 | CUC24 | CUC8 | CUC9 | CUC3 | CUC29 |
| SUC21 | SUC25 | SUC4 | SUC5 | SUC24 | SUC8 | SUC9 | SUC3 | SUC29 |

**Transition phase** 
Finally the transition phase will consist in 2 iterations: the alpha release and beta release, with the final deployment of the system after those. This phase will have a fixed cost of 2000€

## Components design
> ⚠️ **Note** A better approach on component design was added into the page [version control](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Version-control)

As we are working with Maven the project will be structured in modules,with one component implemented inside each module. For that, the name of the components that are going to be implemented will have the next names:

Component name | Iteration | Use Case | Starting Version
-- | -- | -- | -- |
userManagement | 1 | CUC18, SUC18 | 0.0.1 
bibliographicCatalog| 2 | CUC19, SUC19 | 0.0.1
bibliographicCatalog| 5 | CUC1, SUC1 | 0.1.1
bibliographicCatalog| 9 | CUC4, SUC4| 0.2.1
loanManagement| 3 | CUC20, SUC20 | 0.0.1
loanManagement| 10 | CUC5, SUC5 | 0.1.1
loanManagement| 14 | CUC3, SUC3 | 0.2.1
reservationManagement| 4 | CUC22, SUC22 | 0.0.1
reservationManagement| 7 | CUC21, SUC21 | 0.1.1
reservationManagement| 12 | CUC8, SUC8 | 0.2.1
reservationManagement| 13 | CUC9, SUC9 | 0.3.1
systemManagement | 8 | CUC25, SUC25 | 0.0.1
systemManagement | 11 | CUC24, SUC24 | 0.1.1
systemManagement | 15 | CUC29, SUC29 | 0.2.1
security | 6 | CUC0, SUC0 | 0.0.1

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
Reunion |30 € |25 €
Management | 150 € |135 €


For getting the final cost of the project we created this [excel](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc.aspx?sourcedoc=%7B34e6c3af-5449-4e47-95c8-bbc144a09850%7D&action=edit&wdprevioussession=6c3f304c-e8b2-8f17-c8f0-6b4cf4fae4ea&wdenableroaming=1&wdlcid=es&wdorigin=Other&wdredirectionreason=Force_SingleStepBoot&wdinitialsession=e5b5e548-c566-590a-2928-c4fb39e4e274&wdrldsc=3&wdrldc=1&wdrldr=ContinueInExcel) table with the hours of RADIT for each iteration, getting the following result:
- Total hours: 1135
- Total cost: 48.215 €

The imputation table for our proyect can be found in the following with the estimated vs the real (simulated) hours [link](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7B4008ce03-1082-43f9-9113-738147f33940%7D&wdOrigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1762523578418&web=1)

### Project Calendar
This will be the calendar we will follow for the project, starting Elaboration phase on 10/11/2025 and finishing with the last release on 19/12/25.
[calendar](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7B6f061f9a-738c-44dd-9e0d-42ebb8fdd878%7D&wdOrigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1763317679385&web=1)
<img width="1047" height="518" alt="image" src="https://github.com/user-attachments/assets/b06614c4-9020-4e7f-9a1c-0c2b12ffbca9" />

