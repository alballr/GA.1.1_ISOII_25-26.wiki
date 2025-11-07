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
**Students (as basic users)**

- **FR1:** Search and browse the bibliographic catalog (books, journals, theses, digital resources) in general.  

- **FR2:** Search and browse bibliographic materials relevant to each enrolled course. 

- **FR3:** Reserve and renew loans of library materials.  

- **FR4:** Access electronic resources (databases, e-books, etc.) with appropriate rights management.  

- **FR5:** Manage loan history.  

- **FR6:** Request the acquisition of bibliographic materials, both general and course-specific.  

- **FR7:** Receive notifications regarding loan due dates and reservation availability.  

- **FR8:** Request the use of physical spaces such as meeting rooms or study areas.  

- **FR9:** Request the use and loan of specific hardware (e.g., laptops, desktop computers, tablets).  

- **FR10:** Access study groups organized by course or by topic of interest.  

- **FR11:** Access general and specialized reading clubs.  

**Faculty and Researchers**

All functionalities available to students, plus:  

- **FR12:** Manage recommended reading lists for courses.  

- **FR13:** Manage bibliographic resources and subscriptions for research projects.  

- **FR14:** Manage study groups. 

- **FR15:** Access usage statistics for student resources or research group members.  

- **FR16:** Extended access to restricted resources funded by research projects.  

- **FR17:** Request bibliometric studies of R&D activity for specific calls (e.g., applications for Research Assessment Exercises or ANECA accreditations).  

**For Library Staff**

- **FR18:** Create, update, and delete library user accounts.  

- **FR19:** Create, update, and delete bibliographic records.  

- **FR20:** Manage loans and returns.  

- **FR21:** Control reservations and renewals.  

- **FR22:** Maintain inventory and track physical materials.  

- **FR23:** Generate operational reports on the use of hardware and electronic resources. 

**For System Administrators**

- **FR24:** Configure system parameters (loan policies, schedules, etc.). 

- **FR25:** Manage roles and permissions.  

- **FR26:** Audit activities.  

- **FR27:** Integrate with other university systems (e.g., academic system). 

- **FR28:** Generate global statistics and usage reports.  

- **FR29:** Manage system updates. 

## 2. Map FR to Use Cases.
One functional requirement will me mapped into one use case.
|Functional Requirement | Use Case | Funcionality |
|-- | -- | -- |
|FR1 | UC1 | Search and browse the bibliographic catalog in general |
|FR2 | UC2 | Search and browse bibliographic materials relevant to each enrolled course |
|FR3 | UC3 | Reserve and renew loans of library materials |
|FR4 | UC4 | Access electronic resources with appropriate rights management |
|FR5 | UC5 | Manage loan history |
|FR6 | UC6 | Request the acquisition of bibliographic materials, both general and course-specific |
|FR7 | UC7 | Receive notifications regarding loan due dates and reservation availability |
|FR8 | UC8 | Request the use of physical spaces such as meeting rooms or study areas |
|FR9 | UC9 | Request the use and loan of specific hardware |
|FR10 | UC10 | Access study groups organized by course or by topic of interest |
|FR11 | UC11 | Access general and specialized reading clubs |
|FR12 | UC12 | Manage recommended reading lists for courses |
|FR13 | UC13 | Manage bibliographic resources and subscriptions for research projects |
|FR14 | UC14 | Manage study groups |
|FR15 | UC15 | Access usage statistics for student resources or research group members |
|FR16 | UC16 | Extended access to restricted resources funded by research projects |
|FR17 | UC17 | Request bibliometric studies of R&D activity for specific calls |
|FR18 | UC18 | Create, update, and delete library user accounts |
|FR19 | UC19 | Create, update, and delete bibliographic records |
|FR20 | UC20 | Manage loans and returns |
|FR21 | UC21 | Control reservations and renewals |
|FR22 | UC22 | Maintain inventory and track physical materials |
|FR23 | UC23 | Generate operational reports on the use of hardware and electronic resources |
|FR24 | UC24 | Configure system parameters (doubt) |
|FR25 | UC25 | Manage roles and permissions |
|FR26 | UC26 | Audit activities (doubt) |
|FR27 | UC27 | Integrate with other university systems |
|FR28 | UC28 | Generate global statistics and usage reports |
|FR29 | UC29 | Manage system updates |

### Use Case Diagrams

## 3. Select the priority of the Use Cases.
The assignation of priorities will follow this criteria:
**PRIORITIES** 
- Priority 1: This type or priority will be used when the use case is essential and necessary for the basic functioning of the system.
- Priority 2: They will be the use cases that are important.
- Priority 3: It will be the use cases that are not primary but, are relevant.
- Priority 4: This will be the use cases that are optional, but we will implement for the having a better project.

| Use Case | Functionality | Priority |
| -- | -- | -- |
| UC1 | Search and browse the bibliographic catalog in general | 1 |
| UC2 | Search and browse bibliographic materials relevant to each enrolled course | 2 |
| UC3 | Reserve and renew loans of library materials | 1 |
| UC4 | Access electronic resources with appropriate rights management | 1 |
| UC5 | Manage loan history | 2 |
| UC6 | Request the acquisition of bibliographic materials, both general and course-specific | 1 |
| UC7 | Receive notifications regarding loan due dates and reservation availability | 4 |
| UC8 | Request the use of physical spaces such as meeting rooms or study areas | 1 |
| UC9 | Request the use and loan of specific hardware | 1 |
| UC10 | Access study groups organized by course or by topic of interest | 4 |
| UC11 | Access general and specialized reading clubs | 4 |
| UC12 | Manage recommended reading lists for courses | 3 |
| UC13 | Manage bibliographic resources and subscriptions for research projects | 2 |
| UC14 | Manage study groups | 3 |
| UC15 | Access usage statistics for student resources or research group members | 4 |
| UC16 | Extended access to restricted resources funded by research projects | 2 |
| UC17 | Request bibliometric studies of R&D activity for specific calls | 4 |
| UC18 | Create, update, and delete library user accounts | 1 |
| UC19 | Create, update, and delete bibliographic records | 1 |
| UC20 | Manage loans and returns | 1 |
| UC21 | Control reservations and renewals | 1 |
| UC22 | Maintain inventory and track physical materials | 2 |
| UC23 | Generate operational reports on the use of hardware and electronic resources | 4 |
| UC24 | Configure system parameters(doubt) | 1 |
| UC25 | Manage roles and permissions | 1 |
| UC26 | Audit system activities(doubt) | 3 |
| UC27 | Integrate with other university systems | 3 |
| UC28 | Generate global statistics and usage reports | 4 |
| UC29 | Manage system updates | 2 |

## 4. Planning the iterations.
One use case will be mapped to into one iteration.

| Iteration | Use Case |
| -- | -- |
| it1 | CUC18, SUC18 |
| it2 | CUC19, SUC19 |
| it3 | CUC20, SUC20 |
| it4 | CUC22, SUC22 |
| it5 | CUC1, SUC1 |
| it11 | CUC21, SUC21 |
| it12 | CUC25, SUC25 |
| it13 | CUC5, SUC5 |
| it14 | CUC4, SUC4 |
| it15 | CUC3, SUC3 |
| it16 | CUC8, SUC8 |
| it17 | CUC9, SUC9 |
| it18 | CUC24, SUC24 |
| it19 | CUC29, SUC29 |

## 5. Proyect Agenda

### Planning phases 

**Inception phase** 

The inception will consist of only one iteration It0 with a general cost of 1000€ consisting on the planification of the rest of the phases as well as the deadlines of the project. 

**Elaboration phase**

For this phase we will construct the project architecture baseline implementing the most critical use cases. We decided that these ones were the use cases with priority 1. 
| it1| it2 | it3 | it4 | it5|
| -- | -- | -- | -- | -- |
| CUC18, SUC18 | CUC19, SUC19 | CUC20, SUC20 |  CUC22, SUC22 | CUC1, SUC1 |


**Construction phase** 

In this phase we will work on the rest of the functional requirements, resulting in the following iterations: 
| it6| it7| it8 | it9 | it10|it11|it12|it13|it14|
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| CUC21, SUC21 | CUC25, SUC25 | CUC5, SUC5 |   CUC4, SUC4 | CUC3, SUC3 | CUC8, SUC8 | CUC9, SUC9 | CUC24, SUC24 | CUC29, SUC29 |

**Transition phase** 

Finally the transition phase will consist in 2 iterations: the alpha release and beta release, with the final deployment of the system after those. The cost of the whole phase will be 2000€

### Hour plannification and costs

### Calendar of  the project
All the previous assumptions and time decisions lead to this calendar for the proyect, starting the elaboration phase on 10/11 and finishing the releases on 19/12 with the final release.

<img width="1109" height="612" alt="image" src="https://github.com/user-attachments/assets/c1a24158-7fa6-4376-be30-cec6e9df2623" />

This is another view of the calendar with the scheduled days for each commit
<img width="1095" height="587" alt="image" src="https://github.com/user-attachments/assets/fb079686-bd5e-4d1b-8824-a1a3c4892dfe" />
<img width="1095" height="225" alt="image" src="https://github.com/user-attachments/assets/32684a11-6137-4d4c-ab01-5e24bae41d37" />

The calendars can also be seen in the following links with higher quality [calendar1](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc.aspx?sourcedoc=%7B5781e5e5-cc0e-4251-b894-5b0cbecb260e%7D&action=edit&wdPreviousSession=41882e3f-3e83-e8f0-c139-ad4f76a8d865) [calendar2](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc.aspx?sourcedoc=%7Bb243e2b8-c327-4f1f-a774-fa73ee7099ad%7D&action=edit&wdorigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdexp=TEAMS-TREATMENT&wdhostclicktime=1762504177585&wdenableroaming=1&wdlcid=es&wdredirectionreason=Force_SingleStepBoot&wdinitialsession=bae7874d-35bd-eae0-3187-3167ba8667be&wdrldsc=2&wdrldc=1&wdrldr=ContinueInExcel)

<!--EndFragment-->
</body>
</html>
