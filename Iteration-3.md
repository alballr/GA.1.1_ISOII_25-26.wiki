Made by:
* Lucía Sánchez-Chiquito Gómez
* Irem Batigun

## Iteration 3 requirements
**Lucía Sánchez-Chiquito Gómez | 10/11/2025 | 09:25| 19:18| 6 hours | requirements iteration 3**

On this iteration we have to develop the use case 20: manage loans and returns. To do this we analysed the requirements for both the server and client and designed the use case diagrams for each of them.

### Requirement analysis 
<img width="233" height="266" alt="image" src="https://github.com/user-attachments/assets/058f5483-7f13-40de-9723-f41ee381bf5c" />

### Client use case diagram
<img width="631" height="376" alt="image" src="https://github.com/user-attachments/assets/edd311e9-78a5-41f5-84e6-4695873a23df" />

### Server use case diagram
<img width="756" height="508" alt="image" src="https://github.com/user-attachments/assets/b03b7f8a-71d8-466e-8761-75970825c179" />

### Basic workflow

### Client basic workflow
<img width="940" height="189" alt="image" src="https://github.com/user-attachments/assets/2a366ab9-e71b-451c-b447-c495f2ffa4a9" />

### Server´s basic workflow
<img width="940" height="141" alt="image" src="https://github.com/user-attachments/assets/463c45d0-5ddb-4b42-a033-9bf47acd8e9e" />


## Iteration 3 Analysis
**İrem Batıgün | 10/11/2025 | 11:45 | 00:55 | 9 hours | analysis iteration 3**

In this part we modelled the *manage loans and returns* use case using the same client/server separation as in the requirements. First we defined the static structure (UI – Control – Loan entity), then we described the message flow for both client and server applications.

### Static View's Class Diagram

#### Client Application
<img width="741" height="136" alt="image" src="https://github.com/user-attachments/assets/4200732e-351d-42d6-a26b-539196f431b8" />

#### Server Application
<img width="800" height="120" alt="image" src="https://github.com/user-attachments/assets/189a2481-471a-42a6-a3a9-ce16cd3dd379" />

### Dynamic View's Communication Diagram

#### Client Application
<img width="935" height="362" alt="image" src="https://github.com/user-attachments/assets/004c2403-0023-49ea-9ec7-0a650f1eecd0" />

#### Server Application
<img width="890" height="370" alt="image" src="https://github.com/user-attachments/assets/60533280-480c-421f-a8d8-0564206eac84" />


## Iteration 3 Design
**İrem Batıgün & Lucía Sánchez-Chiquito Gómez | 11/11/2025 | 12.30 | 23.15 | 7,5 hours (each one) | design of iteration 3**

In this phase, we refined the *manage loans and returns* use case by detailing the system architecture in terms of layers.  
Both **Client** and **Server** applications were designed using the three-tier structure: **Presentation**, **Domain**, and **Persistence**.  
Each diagram specifies the main classes, their responsibilities, and how they interact through dependencies.

- The **Client-side**, in this diagram we see how the client will manage the loans and the required attributes and methods 

#### Client Class Diagram (made by Lucía)
<img width="1630" height="449" alt="image" src="https://github.com/user-attachments/assets/cc2276fc-3b66-4aef-89ae-05e7c84e246c" />


- The **Server-side** diagram shows how the backend handles requests through `systemClientUI`, processes them in `controlLoanReturn`, and stores or retrieves loan data using the `Agent` class from the persistence layer.

#### Server Class Diagram (made by Irem)
<img width="1460" height="300" alt="image" src="https://github.com/user-attachments/assets/fe28e8a0-403d-49a0-b861-887265561643" />


## Iteration 3 Implementation

**İrem Batıgün & Lucía Sánchez-Chiquito Gómez | 13/11/2025 | 13.30 | 23.15 | 17 hours (each one) | implementation of iteration 3**

On this phase we forward engineered our diagrams in order to develop the code

#### Client Implementation

<img width="276" height="179" alt="image" src="https://github.com/user-attachments/assets/a3ba0ba1-ce60-40fc-a63e-a99cdec6a2c8" />

#### Server Implementation (Maven Module)

This view shows the server-side Maven module `it3_implementation_server` for the *manage loans and returns* use case, organized into **Presentation**, **Domain**, and **Persistence** packages.

<img width="280" height="227" alt="image" src="https://github.com/user-attachments/assets/7fb08721-0b3f-49cd-831a-479a85d0f2b8" />

## Iteration 3 testing
**İrem Batıgün & Lucía Sánchez-Chiquito Gómez | 13/11/2025 | 14.30 | 23.15 | 9 hours (each one) | testing of iteration 3**

#### Client tests

<img width="317" height="163" alt="image" src="https://github.com/user-attachments/assets/a3b516bf-0f8c-40dd-98a8-ca98f76f384e" />
