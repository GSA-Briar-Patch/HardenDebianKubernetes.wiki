
<!--- Replace [Name of Component] with your component name --->          
# [Name of Component] Component Plan


## Technical Evaluation Process 1.5
<!--- Replace [x] with version number --->
Component Version [x].[x]

Published by 
BSP Security <bsp.security@gsa.gov.

---

<details><summary><h1>Table of Contents</h1></summary><p>
 
### [1. Overview](#1-overview)  

[1.1  BSP Impact Assessment Justification](#1-1-bia)  

[1.2  Component Type](#1-2-ctype)

[1.3  EARC Status](#1-3-earc)

[1.4  FedRamp](#1-4-fed)
 
[1.5  Component Support Type](#1-5-supp-type)

[1.6  Component URL](#1-6-comp-url)

[1.7  Software Version](#1-7-version)

[1.8  License](#1-8-license)

[1.9  Technical Evaluation Unique ID](#1-9-tep-uid)

[1.10  Assumptions](#1-10-assump)

[1.11  Document Review](#1-11-doc-rev)

[1.12  Reference Documentation](#1-12-ref-doc)

### [2.  Configuration items (Enterprise Services)](#2-config-item)

### [3.  Technical Approach](#3-tech-appr)

### [4.  Configuration](#4-config)

### [5.  Authentication and Authorization](#5-auth-auth)
[5.1  Authentication](#5-1-auth)

[5.2  Authorization](#5-2-auth)

[5.3  Local Accounts](#5-3-local)

[5.4  Service Accounts](#5-4-service)

[5.5  Group Management](#5-5-group-mgmt)

### 6.  Component Configuration Management
6.1 CM Process and Procedures  

6.2 Backup Strategy and version control  

6.3 Restoration Method  

6.4 Release Log for Component   

### 7.  Security Hardening  
7.1 Multifactor authentication  

7.2 Ports and Protocols  

7.3 Baseline Hardening Configuration  

7.4 Data at REST hardening   

7.5 Data In-Transit hardening  

### 8.  Administration
8.1 Patching / Upgrades  

8.2 Logging  

### 9.  Installation and Technical Configuration
9.1 Installation Requirements  

9.2 Configuration Requirements  

9.3 Post Installation Configuration

</p></details>

----

## 1. Overview <a id="1-overview"></a>        
The document covers the technical implementation of a BSP Component.  A BSP Component is an individual technology that is deployed to provide functionality to a service or augment platform capabilities.  A component may have addons which augment its capabilities of the individual component but at no time is a component comprised of multiple components.  This plan is designed to explain how individual components are architected and technically deployed within the BSP platform.  The document will also highlight alignment to core security considerations as documented in the BSP System Security Plan.

### 1.1 BSP Impact Assessment Justification: <a id="1-1-bia"></a>
<!--- Replace text below with jusification statement --->
<!--- Template Instructions: This section is designed for the BSP Technology Evaluation Process. Document here a high level plan of what is to be developed, what it is intended to provide, how the architecture is expected to look and ultimately the service it should support. --->

### 1.2  Component Type: <a id="1-2-ctype"></a>
<!--- Enter an "x" where component type is applicable ensure there are not spaces.  Please select one per section --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [ ] AWS Service
* [ ] Operating System
* [ ] Middleware
* [ ] Web Application
* [ ] Other[specify other]

### 1.3 EARC Staus: <a id="1-3-earc"></a>
<!--- Select Y for Yes and N for NO --->
1.3.1 EARC Approved: [Y/N]  
<!--- Goto https://ea.gsa.gov/#!/applications and search for  your application and copy url into EARC Link.  If no link enter "N/A" --->
1.3.2 EARC URL: 
<!--- ServiceNow ticket goes here --->
1.3.3 Ticket Number: [enter number]  

### 1.4 FedRamp: <a id="1-4-fed"></a>
<!--- Enter an "x" where component type is applicable ensure there are not spaces.  Please select one per section --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [ ] Not Approved
* [ ] Under Review
* [ ] Not Applicable

### 1.5 Component Support Type: <a id="1-5-supp-type"></a>
<!--- Enter an "x" where component type is applicable ensure there are not spaces.  Please select one per section --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [ ] COTS
* [ ] Open Source
* [ ] Custom

1.5.1  License Type
* [ ] Subscription
* [ ] Community
* [ ] Contract

### 1.6 Compnent URL: <a id="1-6-comp-url"></a>
<!--- If the component has a web interface provide the URL of the production instance --->
1.6.1 URL:  <!--- Replace with Component URL --->

### 1.7 Software Version: <a id="1-7-version"></a>
<!--- Enter the software version of the component --->
1.7.1 Software Version:  <!--- Replace with Component URL --->

### 1.8 License: <a id="1-8-license"></a>
<!--- Enter the license type of the component --->
1.8.1 License:  <!--- Provide link to software licensing  --->

### 1.9 Technical Evaluation Unique ID: <a id="1-9-tep-uid"></a>
<!--- Enter the TEP unique ID.  This will be provided by BSP Security.  Contact BSP security for ID --->
1.9.1 TEP ID:  <!--- replace this with TEP UID  --->

### 1.10 Assumptions: <a id="1-10-assump"></a>
This document is technical implementation guide.  It is assumed that the reader of this document understands core service components of this service as highlighted in the Service Catalog.

This is not a System Security Plan (SSP), the document is a technical explanation for core architecture of the BSP component and can be used as a source to be referenced from other core documents but is not intended to replace or be used as an SSP.

<!--- Add additional considerations in this sections.  Considerations are component specific attributes, settings or configurations that the reader of the document must acknowledge in order to fully understand the implementation. --->

### 1.11 Document Reivew: <a id="1-11-doc-rev"></a>
Business processes and technical implementations are continually enhanced and weaknesses in the current practices are being identified regularly.  To ensure that this BSP component maintains a secure and up-to-date environment, the document is reviewed and updated at least annually to ensure that it contains all of the most current and relative information.  All changes related to this document are captured through Github Pull requests to validate review cycle of document:

1.11.1 Author of Document
<!--- Enter authors of this document along with email address.  Example John Doe | john.doe@gsa.gov --->
| Authors Name     | Authors Email Address  | 
|:------------------------ |:---------------------------------|
John Doe | john.doe@gsa.gov

### 1.12 Reference Documentation: <a id="1-12-ref-doc"></a>
<!--- Enter associated documents that are referenced as supporting components techologies for this component.  Example IDM Plan | https://google.idmplan.com --->

## 2. Configuration items (Enterprise Serivces) <a id="2-config-item"></a>  
Configuration items are add-ons that are used to make the component functional based on the way it is used. The table below outlines the configuration items needed to support the component.

<!--- List configuration items in this section.  
<!--- Example 2:  RHEL | 7.2 | Operating system used to host --->
| Configuration Name      | Software Version  | Description  |
|:---------------------- |:-----------------|:--------------------------|
RHEL | 7.2 | Operating System used to host configuration item

## 3. Technical Approach <a id="3-tech-app"></a>
<!--- Template Instructions: Technical Approach provides the technical implementation necessary to address section 1.1.  The approach should provide a full Technical write up of the Architecture of the solution and highlight how it integrates with Configuration items listed in section 2.  This section should not be a summary but will be detailed descriptions of all the inputs and outputs that the components will have. --->

### 3.1 Component Architecture Diagram
<!--- Template instructions:  The diagram should highlight how the component is setup.  The setup should resemble a stack diagram that shows the different overlays and how the configuration items interact with the component.  Critical ports should be highlighted in this diagram and critical integrations should be highlighted. --->

![Image of sample arch diagram add actual diagram into images folder and change URL](https://github.helix.gsa.gov/BSPSecurity/BSP-Document-Library/blob/master/TEP/_Templates/Artifacts/images/Sample.Componet%20(1).png)

### 3.2 Network Architecture Diagram
<!--- Template instructions:  The diagram should highlight how the component communicates over the network.  Some components will only communicate internally within themselves.  Ensure this is hightlighted, for all other components communicating over the network, security groups, ACL's and secure ports MUST be shown. --->

![Image of sample network diagram add actual diagram into images folder and change URL](https://github.helix.gsa.gov/BSPSecurity/BSP-Document-Library/blob/master/TEP/_Templates/Artifacts/images/Sample.Network.diagram.jpg)

## 4. Configuration <a id="4-config"></a>
<!--- Template Instructions:   Configurations refer to settings within the component that are configured as part of the setup process for the component.  While other sections go into detail about specific configurations, this section should capture any settings that are enabled or set as part of the component setup.  Setting examples include timeout settings, encryption settings, network settings,  web server setting and custom settings used to setup the component.  Screen shots are acceptable for this section --->

## 5. Authentication and Authorization <a id="5-auth-auth"></a>
<!--- Template Instructions:  Provide details that relate to any GTD related authentication or authorization details that integrate with your component.  Please add any assumptions that do not conform to the standard Identity and Access Management policies within this section.  Any permissions that are mapped to GTD groups should be called out here as well. --->

### 5.1 Authentication <a id="5-1-auth"></a>
<!--- Template Instructions:  This section is specific to the component.  Do not put yes if the component is relying on the Operating to perform its authentication --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [ ] GTD Authentication
* [ ] ENT Authentication
* [ ] Component Authentication
* [ ] Third Party LDAP Source
* [ ] Other___________ (Specify)

### 5.2 Authorization <a id="5-2-auth"></a>
<!--- Template Instructions:  This section is specific to the component.  Do not put yes if the component is relying on the Operating to perform its authorization --->
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] GTD Authorization
* [ ] ENT Authorization
* [ ] Component Authorization
* [ ] Third Party Authorization
* [ ] Other___________ (Specify)

### 5.3 Local Accounts <a id="5-3-local"></a>
<!--- Template Instructions:  Local accounts are non-GTD accounts which are used either on ther server or within the component itself to perform a function that the component needs.  They are NOT service accounts. --->

<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, local accounts are used
* [ ] No, local accounts are not used

#### 5.3.1 List of local Accounts
<!--- Template Instructions: ONLY! answer this section if you answered yes to section 5.3 --->
<!--- An example has been provided below please change the example below, with in the Resides column please enter either Operating System or Component.  If there are no local accounts please change it to NA | NA | NA | NA --->  

| Account Name      | Resides | Permission level| Description  |
|:---------------------- |:-----------------|:-----------------|:-----------------------------------------------------|
turbotax | Operating System | root access to var directory |  Allows turbo tax to save files locally to root

#### 5.3.3 Local Account Rotation
<!--- Template Instructions:  ONLY! answer this section if you answered yes to section 5.3  --->

Is/Are password(s) rotated every 90 days:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, they are rotated
* [ ] No, they are not rotated

**if no explain:**
<!--- Template Instructions: Provide narrative explaining why accounts can not be rotated --->

#### 5.3.4 Local Account - Personnel Access
The following have access to local accounts:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Entire team
* [ ] (2) 3 or less people
* [ ] (3) 4 or more people on my team
* [ ] (4) No one, managed through secure third party app

**Provide a narritve explaining how team members exchange account information based on the option selected above. :**
<!--- Template Instructions: Explaination should answer the following questions:  
1.  Provide detailed process explaining how members share secrets and account information 
2.  Explain process how secrets and password information are updated when member leaves organization 
3.  Explain how activities are audited and tracked, this should include alerting and traceability of changes --->

### 5.4 Service Accounts <a id="5-4-service"></a>
<!--- Template Instructions: Service Accounts are managed accounts through a centralized LDAP provider.  If the account is not managed by an LDAP provider it is NOT a service Account --->
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, Service Accounts are used
* [ ] No, Service accounts are not used


#### 5.4.1 List of Service Accounts
<!--- Template Instructions: ONLY! answer this section if you answered yes to section 5.4 --->
<!--- An example has been provided below please change the example below, with in the Resides column please enter either Operating System or Component.  If there are no local accounts please change it to NA | NA | NA | NA --->  

| Account Name      | Domain| Permission level| Description  |
|:---------------------- |:-----------------|:-----------------|:-----------------------------------------------------|
turbotax | GTD | root access to var directory |  Allows turbo tax to save files locally to root

#### 5.4.3 Service Account Rotation
<!--- Template Instructions: ONLY! answer this section if you answered yes to section 5.4  --->

Is/Are password(s) rotated every 90 days:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, they are rotated
* [ ] No, they are not rotated

**if no explain:**
<!--- Template Instructions:  Provide narrative explaining why accounts can not be rotated --->

#### 5.4.4 Service Account - Personnel Access
The following have access to local accounts:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Entire team
* [ ] (2) 3 or less people
* [ ] (3) 4 or more people on my team
* [ ] (4) No one, managed through secure third party app

**Provide a narritve explaining how team members exchange account information based on the option selected above. :**
<!--- Template Instructions: Explaination should answer the following questions:  
1.  Provide detailed process explaining how members share secrets and account information 
2.  Explain process how secrets and password information are updated when member leaves organization 
3.  Explain how activities are audited and tracked, this should include alerting and traceability of changes --->

### 5.5 Group Management <a id="5-5-group-mgmt"></a>
<!--- Template Instructions: Provide a narrative describing the process that is used to create and update groups for this component.  The process should be comprehensive and should include the use of any external systems such as service now --->

#### 5.5.1 Local Groups
<!--- Template Instructions: Local Groups include all groups that are used to manage the component that are outside a BSP managed LDAP repository or a BSP managed RBAC solution.  If the component manages its own groups through the use of the components access management system then it qualifies as having local groups. Local groups alos include any local operating system group that is used to manage permissions for the component. Ensure that all accounts in section 5.3.1 that use local permissions are mapped to a group in this section. --->

<!--- An example has been provided below please change the example below.  If there are no local account groups then enter  NA | NA | NA --->

| Account Name      | Group Name  | Permission |
|:----------------------|:-----------------|:------------------------------------|
turbotax | %wheel | Sudo access to the operating system
githubuser | OrgAdmin | Ability to administer all organizations within Github

#### 5.5.2 Domain Groups 
<!--- Template Instructions: Domain Groups include all groups that are used to manage the component through a BSP Managed LDAP repository or a BSP managed RBAC solution.  Ensure that all accounts in section 5.4.1 that use domain permissions are mapped to a group in this section. NOTE APPROVED COMPONENTS WITH LOCAL GROUP ADMINISTRATION ARE NOT CONSIDERED BSP MANAGED REPOSITORIES --->

<!--- An example has been provided below please change the example below.  If there are no local account groups then enter  NA | NA | NA --->

| Account Name      | Group Name  | Permission |
|:----------------------|:-----------------|:------------------------------------|
turbotax | grp-local-admins | Sudo access to the operating system

#### 5.5.3 Roles
<!--- Template Instructions:  Roles consist of a group of permissions defined by the component.  Permissions can be mapped back to domain groups or component specific permission sets that make up the group.  The section will highlight the roles and what they are used for as it relates to functionality within the component.  List out all roles and describe their purpose.
Use <br> to create a new line --->

| Role Name      | Permissions Sets | Descriptions |
|:----------------------|:----------------------|:------------------------------------|
Org Admin | Grants edit access, create new orgs, delete orgs, <br> modify and create permissions | Super user role that admnisters Github

## 6. Configuration Management
All configurations changes for this service will align to the BSP Configuration Management Plan.  This plan outlines procedures and processes needed to make changes to this service.  All changes to this component should be reflected in the following artifacts:
<!--- Template Instructions:  The section is designe to capture all the necessary procedures and artifacts needed to manage changes for the component.  This includes any potential components outside this component that can be impacted based on changes to this component.  --->
| Artifact Name   | Related Component / Service |
|:----------------------|:----------------------|
RHEL Component Plan | Operating System

### 6.1 Backup Strategy and Version Control
<!--- Template Instructions:  For this section provide details about the backup strategy for the component. --->

**1. How is component backed up**


**2. What is the frequency of the backup**


**3. Who is responsible for performing the backups**


**4. Are the backups Encrypted**


### 6.2 Restoration Method
<!--- Template Instructions:  For this section provide details about the backup strategy for the component. --->

**1. What is the restoration procedure for this component**


**2. How are backups tested for restoration**


**3. What is the `frequency that backups are tested**  


**4. Who is reponsible for the restoration of the backups**


### 6.3 Release Log for Component
<!--- Template Instructions:  Release log reflects all patch changes to component and all major changes.  This should be tracked and show a mininum of 12 months worth of notes. --->
<!--- Template Instructions:  Place the URL for the release log of the component. --->
| URL FOR RELEASE LOG   |
|:-----------------------------------------------|
 *example:  https://www.releaselog.gov* |
 
 ## 7.  Security Hardening
 
 ### 7.1 Servers that run this component are part of:
 
 Please select all that apply
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) GTD (BSP Domain)
* [ ] (2) ENT (GSA Domain)
* [ ] (3) Other
Pleae provide a brief summary explaining what other MFA types are being leveraged:


 ### 7.2 Multifactor Authentication
 <!--- Template Instructions:  Mulftifactor applies to all parts of the component used to access the component.  If the component 
 can be accessed both from a web interface and local operating system then it must be indicated. --->

 Please select all that apply
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Operating System MFA
* [ ] (2) Web Interface MFA
* [ ] (3) Other

Pleae provide a brief summary explaining what other MFA types are being leveraged:

### 7.2 Web Interface
 <!--- If the component has a web interface ensure that the privacy settings are aligned to BSP.  Please check all values that are applicable  -->
 Please select all that apply
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Privacy Notification
* [ ] (2) Government System Disclaimer
* [ ] (3) Acceptance of Terms of Use
* [ ] (4) Other
* [ ] (5) N/A Component does not have web interface.

If option (4) is selected please provide summary of what other method is used:


#### 7.2.1 Session Lock
Please select all that apply
<!--- Example: [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Session Lock after 15 minutes
* [ ] (2) Session Lock is greater than 15 minutes but less than an hour
* [ ] (3) Session Lock is greater than an hour
* [ ] (4) Other
* [ ] (5) N/A Component does not have web interface.

If option (4) is selected please provide summary of what other method is used:

#### 7.2.2 Pattern Hiding
Please select all that apply
<!--- Template Instructions:  Pattern Hiding refers to the components ability to lock a screen but prevent the current users screen from being viewed.  -->
<!--- Example: [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Session Lock prevents users from seeing users current session
* [ ] (2) Session Lock uses screen saver to protect session
* [ ] (3) Other
* [ ] (4) N/A Component does not have web interface.