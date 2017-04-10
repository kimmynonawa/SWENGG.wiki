# CSO Activity Processing System

1. [The System](#the-system)
2. [System Users](#system-users)
3. [Business Processes Covered](#business-processes-covered)
4. [Identified Problem Areas](#identified-problem-areas)
5. [System Objectives](#system-objectives)
6. [System Framework](#system-framework)

## The System

The **CSO Activity Processing System** is a system which processes, checks, and approves pre-activity requirements submitted by various student organizations from De La Salle University. _add more_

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
### Models
* Account_model.php
* Activity_model.php
* ApprovalTrademark_model.php
* ContestMechanics_model.php
* Download_model.php
* EquipmentPermit_model.php
* FoodPermit_model.php
* Gosm_model.php
* Notification_model.php
* Org_model.php
* p_forms_model.php
* PPR_model.php
* PreActivity_model.php
* PreActivityDonwload.php
* PreActivityView_model.php
* ViewPreActs_model.php

### Views
* AForm.php
* ApprovalChange.php
* ApprovalTrademarkPDF.php
* ContestMechanicsPDF.php
* CSO_AcceptGOSM.php
* CSO_EditOrg.php
* CSO_GOSM.php
* CSO_GOSM2.php
* CSO_Home.php
* CSO_NewOrg.php
* CSO_ViewPreActs.php
* CSO_ViewPreActs_Aform.php
* CSO_ViewPreActs_ApprovalChangeAct.php
* CSO_ViewPreActs_ApprovalChangeActWithDes.php
* CSO_ViewPreActs_ContestMechanics.php
* CSO_ViewPreActs_ContestMechanics_Academic.php
* CSO_ViewPreActs_FoodEntry.php
* CSO_ViewPreActs_ListOfParticipants.php
* CSO_ViewPreActs_MinorPub.php
* CSO_ViewPreActs_PPR.php
* CSO_ViewPreActs_SAS.php
* CSO_ViewPreActs_SPCA.php
* CSO_ViewPreActs_Trademark.php
* CSO_ViewPreActs2.php
* FoodEntryPermitPDF.php
* login.php
* LOP.php
* ORG_AddGOSM.php
* ORG_AddGOSM2.php
* ORG_download.php
* ORG_FillOutOtherReq.php	
* ORG_GOSM.php
* ORG_GOSM2.php
* ORG_Home.php
* ORG_PreAct.php
* ORG_PreAct_AForm2.php
* ORG_PreAct_AFormGOSM.php
* ORG_PreAct_AFormNotInGOSM.php
* ORG_PreAct_AFormSAS.php
* ORG_PreAct_ApprovalChangeActDetails.php
* ORG_PreAct_ApprovalChangeActDetails_Cancel.php
* ORG_PreAct_ApprovalChangeActDetails_ComDes.php
* ORG_PreAct_ApprovalUseTrademark.php
* ORG_PreAct_ApprovalUseTrademark2.php
* ORG_PreAct_ContestMechanics.php
* ORG_PreAct_EquipmentEntry.php
* ORG_PreAct_FoodEntryPermit.php
* ORG_PreAct_FoodEntryPermit2.php
* ORG_PreAct_ListOfParticipants.php
* ORG_PreAct_MinorPublicationProposal.php
* ORG_PreAct_MinorPublicationProposal2.php
* ORG_PreAct_PPR.php
* ORG_PreAct_PPR2.php
* ORG_PreAct_PPR3.php
* ORG_PreAct_PPR4.php
* ORG_PreAct_PPR5.php
* ORG_PreAct_PPR5Confirm.php
* ORG_PreAct_PPR6.php
* ORG_PreAct_SpecialApprovalSlip.php
* ORG_PreAct_SpecialPermitCampusAccess.php
* ORG_PreAct_SpecialPermitCampusAccess2.php
* ORG_PreAct_SpecialPermitCampusAccess3.php
* ORG_ViewPreActs.php
* ORG_ViewPreActs_Aform.php
* ORG_ViewPreActs_ApprovalChangeAct.php
* ORG_ViewPreActs_ApprovalChangeActWithDes.php
* ORG_ViewPreActs_ContestMechanics.php
* ORG_ViewPreActs_ContestMechanics_Academic.php
* ORG_ViewPreActs_FoodEntry.php
* ORG_ViewPreActs_ListOfParticipants.php
* ORG_ViewPreActs_MinorPub.php
* ORG_ViewPreActs_PPR.php
* ORG_ViewPreActs_SAS.php
* ORG_ViewPreActs_SPCA.php
* ORG_ViewPreActs_Trademark.php
* ORG_ViewPreActs2.php
* PPRPDF.php
* SAS.php
* SPCA.php

### Controllers
* Account.php
* Cathy.php
* Cso.php
* Download.php
* DownloadPreacts.php
* Gosm.php
* Notif.php
* Org.php
* P_forms_controller.php
* Pauline.php
* PPR.php
* PreActivity.php
* PreActivityView.php
* ViewPreActivity.php
* ViewPreActs.php

