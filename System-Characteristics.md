# System Characteristics

1. [Characteristics](#characteristics)
2. [Framework](#framework)
3. [UML](#uml)
4. [ERD](#erd)

***

## Characteristics

As per the Software Requirements Specification, the system characteristics are the following:

### User Interface

The user interface follows DLSU's color scheme, which is green & white. It shows notifications on the user dashboards of CSO and the student organizations. The input forms contain guidelines, placeholders, and information based from the physical copies.

### Usability

Since the system is a web application, the users must use desktop computers and may access it via various web browsers such as Google Chrome, Mozilla Firefox, Internet Explorer, etc.

### Security

The system uses CodeIgniter as its framework which utilizes prepared SQL statements upon inserting data in order to avoid SQL injections.

### Data Integrity

The system will be operated with a database which stores data from the forms in order to keep track of its information history should there be a loss or misplacement of the physical forms submitted to CSO.

***


## Framework
### CodeIgniter

CodeIgniter is a rapid development framework for building websites with PHP. It is based on Model-View-Controller (MVC) development pattern which is a kind of software architectural pattern that separates the data or logic of the application, user inputs, and representation of the information. According to tutorials point, CodeIgniter was created by EllisLab, but is now a project of the British Columbia Institute of Technology. 

### Models
* Account_model
* Download_model
* Gosm_model
* index
* Notification_model
* Org_model
* PreActivity_model
* ViewPreActs_model

### Views
* AForm
* ApprovalChange
* ApprovalTrademarkPDF
* checktest
* ContestMechanicsPDF
* CSO_AcceptGOSM
* CSO_EditOrg
* CSO_GOSM
* CSO_GOSM1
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
* CSO_ViewPreActs_SASAform
* CSO_ViewPreActs_SASCancel
* CSO_ViewPreActs_SASChange
* CSO_ViewPreActs_SASGOSM
* CSO_ViewPreActs_SASLate
* CSO_ViewPreActs_SASTermend
* CSO_ViewPreActs_SPCA
* CSO_ViewPreActs_Trademark
* CSO_ViewPreActs1
* FoodEntryPermitPDF
* login
* LOP
* ORG_AddGOSM
* ORG_AddGOSM2
* ORG_download
* ORG_FillOutOtherReq
* ORG_FillOutOtherReq2
* ORG_GOSM
* ORG_GOSM1
* ORG_GOSM2
* ORG_Home
* ORG_ORG_FillOutOtherReqs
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
* ORG_ViewPreActs_SASAform
* ORG_ViewPreActs_SASCancel
* ORG_ViewPreActs_SASChange
* ORG_ViewPreActs_SASGOSM
* ORG_ViewPreActs_SASLate
* ORG_ViewPreActs_SASTermend
* ORG_ViewPreActs_SPCA
* ORG_ViewPreActs_Trademark
* ORG_ViewPreActs1
* PPRPDF
* SAS
* SPCA

### Controllers
* Account
* Check
* DownloadPreacts
* Gosm
* Notif
* Org
* PreActivity
* ViewPreActs


***


## UML

![](https://scontent-sin6-1.xx.fbcdn.net/v/t34.0-12/17841654_10203099466403841_951318458_n.png?oh=910250c6cb930294acc82708abf32633&oe=58EDD8AB)

![](https://scontent-sin6-1.xx.fbcdn.net/v/t34.0-12/17821433_10203099466323839_1050500131_n.png?oh=5a0cc5b6b6d353e9287a1b75feb98bf4&oe=58EDD1FF)
***


## ERD

![](https://scontent-sin6-1.xx.fbcdn.net/v/t34.0-12/17888576_10202972740154914_1235898926_n.png?oh=8ec0609d5b817a97999c5b1c34b4aa2d&oe=58EDA928)

