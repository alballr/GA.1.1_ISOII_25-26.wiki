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