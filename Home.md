# CSO Activity Processing System

1. [The System](#the-system)
2. [System Users](#system-users)
3. [Business Processes Covered](#business-processes-covered)
4. [Identified Problem Areas](#identified-problem-areas)
5. [System Objectives](#system-objectives)
6. [System Framework](#system-framework)

## The System

The **CSO Activity Processing System** is a system which processes, checks, and approves pre-activity requirements submitted by various student organizations from De La Salle University. This includes the accomplishment of the forms such as A-Form (Activity Approval Form), PPR (Project Proposal Request), Application for Use of Trademark, Approval Sheet for Minor publications, List of Participants, Approval in Changes in Activity Details, Food Entry Permit, and Special Permit for Campus Access. Overall, the system would guide the student organizations in filling up and submitting their pre-activity requirements for the activities that they stated in their GOSM.
_add more_

***

## System Users

### CSO
CSO, the Council of Student Organizations, is a union of the 42 student organization in De La Salle University founded in 1974. There are four categories under CSO, together forming nine executive teams, namely Internals (composed of the Activity Monitoring Team, Organizational Research and Development, and Training and Development), Externals (composed of the Civic Awareness and Responsibility, Projects and Linkages, and Publicity and Marketing), Finance (composed only of the Finance Team), and Activities and Documentations (composed of the Activity Documentations and Management and the Activity Processing and Screening -- the main users of the system).

CSO APS checks the documents submitted by the organizations, signs and approves the documents, and check for other pending requirements based on the type of activity submitted.

### Student Organizations

The 42 accredited student organizations operating under CSO file pre-activity requirements, which is the scope of the system, and post-activity requirements, which are all processed by CSO. Each organization has their own unique login credentials.

The organizations fill out GOSMs at the start of the term, encode and submit pre-activity requirements, and implement their activities.

***

## Business Processes Covered

### Existing Processes

Based on the GOSM (Goals, Objectives, Strategies, and Measures) submitted at the start of the term, the organization must accomplish various pre-activity forms/requirements prior to the actual date of the activity, some of which are available online ([Online Forms](www.dlsu.edu.ph/offices/sps/student_life/forms.asp)). After completing all the necessary requirements, the organization representative must leave the documents at the rack of the Activity Processing and Screening (APS) team located in the office of CSO. Afterwards, the representative must log the activities on CSO's computer.

The APS team is given a lead time of three to five working days to verify whether or not all fields have been filled out and all the necessary forms have been submitted. Once done, the forms are given to the vice chairperson of the APS team to double check the documents and approve the activity.

If the organization does not comply with all the necessary requirements, the pre-activity forms submitted will be pended. It is up to the organization whether they will re-submit or decide not to push through with the activity. Should the organization decide not to push through, deductions will be incurred on their organization grade.

### BPMN

bat ayaw lumabas ng images pota


### Input Forms

**1. Goals, Objectives, Strategies, Measures (GOSM)**

The GOSM includes the different activities that the student organizations wish to implement for the term. It contains information such as the Person-in-Charge for the activity, date, venue, budget, and more. It is submitted at the start of the term.

**2. Activity Approval Form (A-Form)**

The A-Form is filled out in order to determine various details about the activity. It includes the activity type and activity nature, which determine the documents and forms which need to be submitted.

**3. Project Proposal Form (PPR)**

The PPR contains a more comprehensive outline of the proposed activity. It includes the program design, source of funds, expenses, project heads, and more.

**4. Special Approval Slip (SAS)**

The SAS is submitted whenever there are different concerns that need to be addressed, such as changes in activity details, cancellation, etc.

**Other forms**

**5. Approval of Changes in Activity Details**

**6. Contest Mechanics**

**7. Food Entry Permit**

**8. List of Participants (LOP)**

**9. Minor Publication Proposal**

**10. Special Permit for Campus Access (SPCA)**

**11. Use of Trademark** 

***

## Identified Problem Areas

As per the Software Requirements Specification, the problem areas identified in the existing process are the following:

* The data found on the forms submitted are not consistent;
* The fields in the different forms submitted are not all filled out;
* Not all of the required documents are attached and submitted.

***

## System Objectives

As per the Software Requirements Specification, the system objectives are the following:

### General Objective

The software aims to provide a system that processes, checks, and approves submitted pre-activity forms in order to mitigate the inconsistent information and incomplete requirements that the Council of Student Organizations encounter in handling and checking their forms.

### Specific Objectives

* To provide a facility for the Council of Student Organizations for the approval of pre-activities;
* To provide a facility for viewing all activities of organizations upon submission of requirements;
* To provide a calendar of an organization's upcoming activities;
* To provide a pre-activity form completion guided with instructions and predefined information from other related forms;
* To reduce errors and inconsistencies in handling forms;
* To eliminate redundancy in the information in filling up of forms.

***

## System Framework
### Code Igniter
### Models
* Account_model
* Activity_model
* ApprovalTrademark_model
* ContestMechanics_model
* Download_model
* EquipmentPermit_model
* FoodPermit_model
* Gosm_model
* Notification_model
* Org_model
* p_forms_model
* PPR_model
* PreActivity_model
* PreActivityDonwload
* PreActivityView_model
* ViewPreActs_model

### Views
* AForm
* ApprovalChange
* ApprovalTrademarkPDF
* ContestMechanicsPDF
* CSO_AcceptGOSM
* CSO_EditOrg
* CSO_GOSM
* CSO_GOSM2
* CSO_Home
* CSO_NewOrg
* CSO_ViewPreActs
* CSO_ViewPreActs_Aform
* CSO_ViewPreActs_ApprovalChangeAct
* CSO_ViewPreActs_ApprovalChangeActWithDes
* CSO_ViewPreActs_ContestMechanics
* CSO_ViewPreActs_ContestMechanics_Academic
* CSO_ViewPreActs_FoodEntry
* CSO_ViewPreActs_ListOfParticipants
* CSO_ViewPreActs_MinorPub
* CSO_ViewPreActs_PPR
* CSO_ViewPreActs_SAS
* CSO_ViewPreActs_SPCA
* CSO_ViewPreActs_Trademark
* CSO_ViewPreActs2
* FoodEntryPermitPDF
* login
* LOP
* ORG_AddGOSM
* ORG_AddGOSM2
* ORG_download
* ORG_FillOutOtherReq
* ORG_GOSM
* ORG_GOSM2
* ORG_Home
* ORG_PreAct
* ORG_PreAct_AForm2
* ORG_PreAct_AFormGOSM
* ORG_PreAct_AFormNotInGOSM
* ORG_PreAct_AFormSAS
* ORG_PreAct_ApprovalChangeActDetails
* ORG_PreAct_ApprovalChangeActDetails_Cancel
* ORG_PreAct_ApprovalChangeActDetails_ComDes
* ORG_PreAct_ApprovalUseTrademark
* ORG_PreAct_ApprovalUseTrademark2
* ORG_PreAct_ContestMechanics
* ORG_PreAct_EquipmentEntry
* ORG_PreAct_FoodEntryPermit
* ORG_PreAct_FoodEntryPermit2
* ORG_PreAct_ListOfParticipants
* ORG_PreAct_MinorPublicationProposal
* ORG_PreAct_MinorPublicationProposal2
* ORG_PreAct_PPR
* ORG_PreAct_PPR2
* ORG_PreAct_PPR3
* ORG_PreAct_PPR4
* ORG_PreAct_PPR5
* ORG_PreAct_PPR5Confirm
* ORG_PreAct_PPR6
* ORG_PreAct_SpecialApprovalSlip
* ORG_PreAct_SpecialPermitCampusAccess
* ORG_PreAct_SpecialPermitCampusAccess2
* ORG_PreAct_SpecialPermitCampusAccess3
* ORG_ViewPreActs
* ORG_ViewPreActs_Aform
* ORG_ViewPreActs_ApprovalChangeAct
* ORG_ViewPreActs_ApprovalChangeActWithDes
* ORG_ViewPreActs_ContestMechanics
* ORG_ViewPreActs_ContestMechanics_Academic
* ORG_ViewPreActs_FoodEntry
* ORG_ViewPreActs_ListOfParticipants
* ORG_ViewPreActs_MinorPub
* ORG_ViewPreActs_PPR
* ORG_ViewPreActs_SAS
* ORG_ViewPreActs_SPCA
* ORG_ViewPreActs_Trademark
* ORG_ViewPreActs2
* PPRPDF
* SAS
* SPCA

### Controllers
* Account
* Cathy
* Cso
* Download
* DownloadPreacts
* Gosm
* Notif
* Org
* P_forms_controller
* Pauline
* PPR
* PreActivity
* PreActivityView
* ViewPreActivity
* ViewPreActs

