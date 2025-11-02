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
| it1 | UC1 |
| it2 | UC3 |
| it3 | UC4 |
| it4 | UC6 |
| It5 | UC8 |
| it6 | UC9 |
| it7 | UC18 |
| it8 | UC19 |
| it9 | UC20 |
| it10 | UC21 |
| it11 | UC24 |
| it12 | UC25 |
| it13 | UC2 |
| it14 | UC5 |
| it15 | UC13 |
| It16| UC16 |
| it17 | UC22 |
| it18 | UC29 |
| It19 | UC12 |
| It20 | UC14 |
| It21 | UC26 |
| It22 | UC27 |
| It23 | UC7 |
| It24 | UC10 |
| It25 | UC11 |
| It26 | UC15 |
| It27 | UC17 |
| It28 | UC23|
| it29 | UC28 |


<!--EndFragment-->
</body>
</html>
