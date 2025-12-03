# Software Quality

## Overview
Quality management in software engineering ensures that the system not only functions correctly but also maintains dependability, usability, and long-term sustainability. According to ISO/IEC 25010, software quality is defined as the degree to which a system satisfies stated and implied needs under specified conditions. In our project, quality has been considered from the early design stages (“quality by design”), following the Unified Development Process (UDP) principles.

For the UCLM Library Management System, the development team identified and confirmed three key quality characteristics that will guide both development and quality assurance throughout the next iterations:

- **Security**
- **Usability**
- **Maintainability**

These characteristics reflect the nature of our system; a multi-user, client-server application that manages sensitive academic and personal data while being accessible, reliable, and easy to evolve.

---

## 1. Security
Security ensures that the software protects data and services against unauthorized access, misuse, or corruption. Because our library management system handles user credentials, loan histories, and academic materials, security is treated as a central quality attribute.
>We integrate it through layered authentication, encrypted communications, and strict access control for each user role (students, staff, administrators). For that we have separated very well the interfaces of each role, using different functionalities of the components.

### Sub-characteristics:
- **Confidentiality:**  
  Sensitive user and bibliographic information is only accessible to authorized users. The system implements the University’s Single Sign-On (SSO) service for authentication, ensuring secure access. Database connections use encrypted communication (SSL/TLS), and credentials are never stored in plain text. 

> For managing the correct log in of the users we added to the functional requirements a new one regarding "login and logout" that was not in the initial planification.

- **Integrity:**  
  All transactions involving loans, reservations, and user updates are atomic and validated through server-side logic to prevent unauthorized modifications or data inconsistencies. Referential integrity is preserved via MySQL constraints and validation layers.

- **Non-Repudiation:**  
  The system logs every significant action (loan creation, return, configuration change) with timestamps and user identifiers. This audit trail guarantees that no user can deny having performed a specific operation.

- **Responsibility:**  
  Each system role (student, librarian, administrator) is associated with specific permissions. The role-based access control (RBAC) model ensures accountability and prevents privilege misuse.

- **Authenticity:**  
  Users are authenticated through the university’s official identity provider (SSO), guaranteeing that only legitimate members of the institution access the system. Token-based sessions ensure that all communications originate from verified sources.

---

## 2. Usability
Usability ensures that the software can be effectively used by its intended audience; in our case, students, faculty, librarians, and administrators. Since this system will serve daily academic activities, the design focuses on accessibility, clarity, and error prevention.

### Sub-characteristics:
- **Capacity to Recognize Its Adequacy:**  
  Each user interface (web and mobile) clearly communicates its purpose and available features. For instance, students can easily identify book reservation and renewal sections, while administrators see system configuration panels.

- **Capacity to Be Used:**  
  The interfaces are intuitive and consistent across platforms. Buttons, labels, and icons follow standardized conventions to ensure familiarity and ease of navigation.

- **Protection from User Errors:**  
  The system provides confirmation dialogs before critical actions (e.g., deleting records), input validation for all forms, and contextual help messages to prevent mistakes.

- **User Interface Aesthetics:**  
  The visual design adopts a minimalist and modern style, with coherent color palettes, spacing, and typography. Accessibility standards (contrast ratio, font size) are respected to enhance readability.

- **Capacity of Technical Learning:**  
  The design minimizes the learning curve; even new users can perform core operations after minimal guidance. Tooltips and inline explanations facilitate self-learning.

- **Technical Accessibility:**  
  The application is responsive and compatible with assistive technologies (screen readers). It is accessible via modern browsers and mobile devices, ensuring inclusivity for all users.

---

## 3. Maintainability
Maintainability ensures that the system can be efficiently analyzed, modified, extended, and tested throughout its lifecycle. Given that the project follows the UDP methodology, modularization and version control (via Maven and GitHub) play a central role in maintaining long-term code quality.

### Sub-characteristics:
- **Modularity:**  
 The system is divided into independent modules (e.g., User Management, Loan Management, BibliographicRecord, ). Each module has clear interfaces following the MVC pattern, reducing dependencies and simplifying debugging.
> For this since the start of the project we separated our components in different maven modules and in two different multimodule projects, one for server and one for client

- **Reusability:**  
  Common components, such as authentication handlers and database utilities, are developed as reusable libraries within the multi-module Maven structure. These can be integrated into future university systems with minimal effort..

- **Capability to Be Modified:**  
  The modular architecture and our versioning make it easy to implement new features or fix bugs without affecting unrelated modules. 

- **Capability to Be Tested:**  
  Each module includes unit and integration tests executed through Maven’s Surefire and Jacoco plugins. These ensure that new updates do not break existing functionality and maintain a minimum coverage of 80%.

---

## Summary
Through these quality characteristics, the UCLM Library Management System aims to achieve a high standard of reliability, safety, and user satisfaction. Security mechanisms protect institutional data, usability principles ensure positive user experience, and maintainability guarantees that the system remains adaptable for future needs, aligning with both the university’s digital transformation goals and the professional standards of software engineering.
