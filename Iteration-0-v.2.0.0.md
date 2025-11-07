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

## 3. Planning the iterations.
Two uses cases (the SUC and CUC of the same FR) will be mapped to into one iteration.

| Iteration | Use Case |
| -- | -- |
| it1 | CUC18 SUC18  |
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