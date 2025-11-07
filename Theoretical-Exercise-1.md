## 1. Functional Requirements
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
## 2. Non-functional requirements
- The system should be accessible from different desktop operating systems (Windows, Linux, macOS) and mobile platforms (Android, iOS, iPadOS) while also guaranteeing web-based access. 
- The system must be interoperable with the University’s Single Sign-On service and the student and faculty management systems. 

## 3. Use Cases
As we are going to implement a client/server application we need to create two different use cases, one for the client and one for the server. Both mapped to the same iteration. 
### 3.1. Client Application

|Functional Requirement | Use Case | Functionality | Priority|
|-- | -- | -- | --|
|FR1 | CUC1 | Search and browse the bibliographic catalog in general. | 1|
|FR2 | CUC2 | Search and browse bibliographic materials relevant to each enrolled course. | 1|
|FR3 | CUC3 | Reserve and renew loans of library materials | 2|
|FR4 | CUC4 | Access electronic resources with appropriate rights management | 2|
|FR5 | CUC5 | Manage loan history | 3|
|FR6 | CUC6 | Request the acquisition of bibliographic materials, both general and course-specific | 3|
|FR7 | CUC7 | Receive notifications regarding loan due dates and reservation availability. | 3|
|FR8 | CUC8 | Request the use of physical spaces such as meeting rooms or study areas. | 2|
|FR9 | CUC9 | Request the use and loan of specific hardware | 2|
|FR10 | CUC10 | Access study groups organized by course or by topic of interest | 2|
|FR11 | CUC11 | Access general and specialized reading clubs | 3|
|FR12 | CUC12 | Manage recommended reading lists for courses | 2|
|FR13 | CUC13 | Manage bibliographic resources and subscriptions for research projects | 2|
|FR14 | CUC14 | Manage study groups | 1|
|FR15 | CUC15 | Access usage statistics for student resources or research group members | 4|
|FR16 | CUC16 | Extended access to restricted resources funded by research projects | 3|
|FR17 | CUC17 | Request bibliometric studies of R&D activity for specific calls | 3|
|FR18 | CUC18 | Create, update, and delete library user accounts | 1|
|FR19 | CUC19 | Create, update, and delete bibliographic records | 1|
|FR20 | CUC20 | Manage loans and returns | 1|
|FR21 | CUC21 | Control reservations and renewals | 2|
|FR22 | CUC22 | Maintain inventory and track physical materials | 1|
|FR23 | CUC23 | Generate operational reports on the use of hardware and electronic resources | 4|
|FR24 | CUC24 | Configure system parameters | 2|
|FR25 | CUC25 | Manage roles and permissions | 2|
|FR26 | CUC26 | Audit activities | 3|
|FR27 | CUC27 | Integrate with other university systems | 1|
|FR28 | CUC28 | Generate global statistics and usage reports | 4|
|FR29 | CUC29 | Manage system updates | 2|

### 3.2. Server Application

|Functional Requirement | Use Case | Functionality | Priority|
|-- | -- | -- | --|
|FR1 | SUC1 | Search and browse the bibliographic catalog in general. | 1|
|FR2 | SUC2 | Search and browse bibliographic materials relevant to each enrolled course. | 1|
|FR3 | SUC3 | Reserve and renew loans of library materials | 2|
|FR4 | SUC4 | Access electronic resources with appropriate rights management | 2|
|FR5 | SUC5 | Manage loan history | 3|
|FR6 | SUC6 | Request the acquisition of bibliographic materials, both general and course-specific | 3|
|FR7 | SUC7 | Receive notifications regarding loan due dates and reservation availability. | 3|
|FR8 | SUC8 | Request the use of physical spaces such as meeting rooms or study areas. | 2|
|FR9 | SUC9 | Request the use and loan of specific hardware | 2|
|FR10 | SUC10 | Access study groups organized by course or by topic of interest | 2|
|FR11 | SUC11 | Access general and specialized reading clubs | 3|
|FR12 | SUC12 | Manage recommended reading lists for courses | 2|
|FR13 | SUC13 | Manage bibliographic resources and subscriptions for research projects | 2|
|FR14 | SUC14 | Manage study groups | 1|
|FR15 | SUC15 | Access usage statistics for student resources or research group members | 4|
|FR16 | SUC16 | Extended access to restricted resources funded by research projects | 3|
|FR17 | SUC17 | Request bibliometric studies of R&D activity for specific calls | 3|
|FR18 | SUC18 | Create, update, and delete library user accounts | 1|
|FR19 | SUC19 | Create, update, and delete bibliographic records | 1|
|FR20 | SUC20 | Manage loans and returns | 1|
|FR21 | SUC21 | Control reservations and renewals | 2|
|FR22 | SUC22 | Maintain inventory and track physical materials | 1|
|FR23 | SUC23 | Generate operational reports on the use of hardware and electronic resources | 4|
|FR24 | SUC24 | Configure system parameters (doubt) | 2|
|FR25 | SUC25 | Manage roles and permissions | 2|
|FR26 | SUC26 | Audit activities (doubt) | 3|
|FR27 | SUC27 | Integrate with other university systems | 1|
|FR28 | SUC28 | Generate global statistics and usage reports | 4|
|FR29 | SUC29 | Manage system updates | 2|

### PRIORITIES  

**Priority 1:** Fundamental to the operation of the system. They represent the baseline functionality required for the system to perform its primary objectives and must be implemented in the initial development phase. 

**Priority 2:** These use cases provide significant functionality that enhances the value and usability of the system. They are important to meet the goals of the project and user expectations 

**Priority 3:** Contribute to the completeness of the system but not critical to the operation. They add relevant features to improve but can be scheduled later. 

**Priority 4:** Supplementary features that are mostly statistic or analytic components.

## 4. Mapping to iterations
<img width="653" height="242" alt="iterations" src="https://github.com/user-attachments/assets/7658b7cc-67e5-40c0-957b-ef76d8c0967a" />

The different colors represent the priority of the use cases(from highest to lowest). 

## Project Agenda
**Inception phase**
The inception will consist of only one iteration It0 with a general cost of 1000€ consisting on the planification of the rest of the phases as well as the deadlines of the project.

**Elaboration phase**
For this phase we will construct the project architecture baseline implementing the most critical use cases. We decided that these ones were the use cases with priority 1 so iterations from 1 to 7.

**Construction phase**
In this phase we will work on the rest of the functional requirements.

**Transition phase**
Finally, the transition phase will consist in 2 iterations: the alpha release and beta release, with the final deployment of the system after those.

### Project calendar 

Taking the previous information into account the project schedule would result like this with the elaboration phase starting on 10-11-25 and the construction phase finishing on 21-01-25 without taking into account official holidays like 25th  December, 1st January and 6th January. 

<img width="1529" height="668" alt="Captura de pantalla 2025-11-07 155752" src="https://github.com/user-attachments/assets/e6df3e99-9583-412d-a828-67f1d945122f" />
This calendar can be seen with better quality in the following [link](https://pruebasaluuclm.sharepoint.com/:x:/r/sites/ISOII-GA.1.1/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7B9113cc63-09bc-432c-9625-82ce34e03195%7D&wdOrigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1762528070257&web=1)
