## Request Handler Microservice

## Request Object
This contains fields a help request object can represent.

-	requesterId: Identifies the user making the request.
-	requestId: represents request unique ID to help uniquely identify the request and avoid duplication.
-	requestDescription: Describes the help request.
-	requestTime: Indicates when the request was made.
-	requestStatus: Represents the current status of the request.
-	requestPriority: Represents urgency or importance level of the help request. It is represented with 'RequestPriority' enum.
-	requestLocation: Specifies location where help is needed. This can be address or coordinates.
-	requestCategory: Represents type of help needed. It is represented with 'RequestCategory' enum.
-	requestType: Specifies whether request requires "in-person" assistance or can be addressed digitally. It is represented with 'RequestType' enum.
-	requestFor: Specifies whether request is for self or someone else.

## RequestStatus Enum
Represents various states a help request can transition through.
-	Created  
-	Matching Volunteer
-	In Progress
-	Resolved 
-	Cancelled <-- Done by our system admins because it is a bad request or beneficiary is NOT responding
-	Deleted <-- Done by the beneficiary
-       Rated By Beneficiary
-       Rated By Volunteer


## RequestPriority Enum
Represents values a help request's urgency/importance level can have.
-	Low
-	Medium
-	High
-	Critical (Note: we will NOT handle any life threatening use cases)

## RequestCategory Enum ([We have a separate doc for these categories](https://github.com/saayam-for-all/request/wiki/Categories-of-Help-Requests))
Represents values for the category of help request can have.


## Request For enum
-	Self
-	Other<-- User is filing request for others. This other person does NOT have account with our system. We should first create this user in our system before creating the request. We need a little more description of this person such as age, sex, language preference etc. These fields will be conditionally shown on the screen.

## RequestType Enum
Represents values type of help request. This is helpful for service providers in understanding the nature of the request and how best to assist the user.
-	In_Person/In_Place <-- Location based help. Geo spatial location is needed for this
-	Remote <-- Remote help. Location is NOT important here.

## Request Microservice Design
This contains required endpoints for creating, updating, and retrieving help requests. 

-	Controller: Defines REST endpoints to handle incoming help request.
-	Service: Implements business logic for managing help request.
-	Repository: Defines interface with the database for CRUD operations.
-	Documentation: Documents API endpoints using tools like Swagger for better understanding and consumption by other developers (?).

## ToDos
-	Update with AWS step functions.

## Flow Diagram (.PNG)
This contains flow diagram of processing of the help request.
Please refer to Embed-diagrams (https://github.com/jgraph/drawio/wiki/Embed-Diagrams) documentation from GitHub to read/write this image.

<!--
![image](https://github.com/saayam-for-all/request/assets/43979219/0a79b4c2-8065-4249-a360-81dae1ae9fdf)


![image](https://github.com/saayam-for-all/request/assets/43979219/d392d759-18b0-42f3-bfca-b04665fe8439)


![image](https://github.com/saayam-for-all/request/assets/43979219/2fc2bdd1-5085-4908-840a-a701e7f270b7)


![image](https://github.com/saayam-for-all/request/assets/43979219/05c46be7-754a-4972-9834-cefa8b988022)


![image](https://github.com/saayam-for-all/request/assets/43979219/69ebd181-df82-47b4-b6ff-32e5ef1e4ae3)


![image](https://github.com/saayam-for-all/request/assets/43979219/52b4828f-8afe-4b8a-bd3c-bacef598df64)


![image](https://github.com/saayam-for-all/request/assets/43979219/f23ab4d5-6d67-4785-a46f-c79efe415b20)


![image](https://github.com/saayam-for-all/request/assets/43979219/5ee95241-753f-4ddc-9989-0df735db6eb0)


![image](https://github.com/saayam-for-all/request/assets/43979219/874f9737-579e-47d6-8a07-81bbff5ffc47)
![image](https://github.com/saayam-for-all/request/assets/43979219/e25d1f40-cb27-426c-b04d-204d0d8a37a6)


![image](https://github.com/saayam-for-all/request/assets/43979219/bb755d2c-7bcf-4615-bec3-0ea8ad296f15)
![image](https://github.com/saayam-for-all/request/assets/43979219/78959cf2-6795-4ea8-95e1-212993dbd5f5)
-->

<img src="https://github.com/user-attachments/assets/787fe396-c4f1-4f93-8e27-52a7ced65874" width="800"/>
<img src="https://github.com/user-attachments/assets/d92a92b9-e945-48b5-a9f7-00894e1187f9" width="800"/>
<img src="https://github.com/user-attachments/assets/1418e242-8e11-438a-a265-52a2ac4e126c" width="800"/>
<img src="https://github.com/user-attachments/assets/647c3cb4-2f4e-4443-8f1d-bce82aa8c9e5" width="800"/>
<img src="https://github.com/user-attachments/assets/306a98e0-cca6-4ac4-a812-57556efd270d" width="800"/>
<img src="https://github.com/user-attachments/assets/822451d8-fa33-468c-b742-b5a49862e4aa" width="800"/>
<img src="https://github.com/user-attachments/assets/9ef6d381-61fd-42b4-89f5-05a0924a0c2e" width="800"/>
<img src="https://github.com/user-attachments/assets/cab84872-aef3-41fe-abbf-809e58c3a9d9" width="800"/>

