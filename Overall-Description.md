# Operating Environment
This section provides an overview of the operational environment in which the system will be deployed and run. It outlines the hardware, software, networking, and other components required to ensure the reliable and secure functioning of the web application.

## Hardware Requirements
* Virtual Machines: Running of cloud infrastructure.
* Load Balancer: Distributing incoming traffic across multiple VMs to ensure optimal resource utilization and high availability.

## Software Requirements
* Front end: HTML, CSS and React framework will be used for development purposes.
* Database: MySQL relational database to store and manage application data.
* Web Server: Nginx will be used to serve static files and handle incoming HTTP requests.

## Operating System
The servers will run on the Linux operating system, specifically Ubuntu Server 20.04 LTS. This choice provides
a stable and well-supported environment for hosting the web application.

# User Classes and Characteristics
## Tutor
* Characteristics
  - Professional educators or experts in specific subjects.
  - Active members in the educational community.
* Roles
  * Update Profile: Regularly update their profile information to ensure accuracy.
  * Search for Tuition: Look for suitable tuition assignments based on subjects and locations.
  * Pay Service Fee: Complete service fee payments through integrated payment gateway.
  * Request for Tuition: Apply for tuition assignments that match their expertise and availability.
  * Cancel Tuition Request: Withdraw from a tuition request if needed.
  * Rate and Review Tuition: Provide feedback on their tuition experience

## Guardian
* Characteristics
  * Parents or individuals seeking tutoring services.
* Roles
  * Search for Tutors: Seek tutors that fulfill specific requirements.
  * Request for Tutors: Create requests for tutors with particular qualifications.
  * View Interested Tutors: Access the list of tutors interested in their tuition offers.
  * Cancel Tuition Request: Withdraw tuition requests as needed.
  * Rate and Review Tutors: Provide feedback on the performance of selected tutors.

## Admin
* Characteristics
  * Platform administrators responsible for system management.
  * Monitor and ensure platform integrity.
* Roles
  * Verify Tutors: Validate tutor profiles to prevent fraud registrations.
  * Review Applications: Assess tutor applications for qualifications and authenticity.
  * Cancel Requests: Cancel applications or requests based on responses from tutors and guardians.
  * Remove Users: Remove users based on reported incidents or provided information.
  * Post Tuition: Post tuitions on behalf of guardians to improve their tutor finding process.

# User Needs

# Constraints
This section outlines the various constraints that need to be considered during the development and operation
of the system. These constraints define limitations or requirements that influence the design, functionality,
and deployment of the application.

## Technical constraints
The system must be compatible with the latest versions of commonly used web browsers such as Google
Chrome, Microsoft Edge, Safari.

## Budget Constraints
The development of the system must adhere to the allocated budget of BDT X. This budget includes expenses
related to software licenses, development tools, and personnel costs.

## Resource constraints
The system will be hosted on a cloud-based server with allocated resources of X CPU cores, Y GB of RAM,
and Z GB of storage. The development team must optimize code and configurations to ensure efficient resource
utilization within these limits.

# Assumptions
## Stable Internet Connection
It is assumed that users accessing the system will have a stable internet connection with reasonable bandwidth.

## Responsive Design
It is assumed that the system will incorporate responsive design principles to ensure proper rendering and
usability across various screen sizes and devices, including desktops, tablets, and smartphones.

## Third-Party API Availability
It is assumed that the external APIs (e.g. Bkash) used for data integration will be available and operational
during the application’s usage. Contingency plans will be devised in case of API unavailability or changes that
impact integration.