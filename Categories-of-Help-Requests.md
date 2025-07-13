This page lists all different categories of help requests that our end users might request from our application. 

## 1.0 MVP Supported Help Request Categories

## 1. Clothing and Support

### 1.1. Donate Clothes
- *1.1.1* User navigates to Homepage and clicks on "Create Help Request"
- *1.1.2* User selects "Clothing Assistance" from the request category dropdown
- *1.1.3* User selects "Donate Clothes" → System opens the Donate Clothes page
- *1.1.4* User fills in donation details:
  - Category  
  - Size  
  - Condition  
  - Upload Image (optional)  
  - Location  
  - Preferred drop-off or pickup method  
- *1.1.5* User clicks "Submit Donation"

### 1.2. Borrow Clothes
- *1.2.1* User navigates to Homepage and clicks on "Create Help Request"
- *1.2.2* User selects "Clothing Support" from the request category
- *1.2.3* User selects "Borrow Clothes"
- *1.2.4* User fills in form:
  - Item Name  
  - Category (Men/Women/Kids)  
  - Size  
  - Condition  
  - Quantity  
  - Upload Item Image (optional)  
- *1.2.5* User selects request type:
  - Borrow temporarily  
  - Request as donation (keep the item)  
- *1.2.6* User selects preferred date/time for drop-off or pickup  
- *1.2.7* User clicks "Submit Borrow Clothes Request"  
- *1.2.8* User views borrow status: Pending, Accepted, Completed  

### 1.3. Emergency Clothing Assistance
- *1.3.1* User navigates to Homepage → Clicks "Create Help Request"  
- *1.3.2* User selects "Clothing and Support" → Clicks "Emergency Assistance"  
- *1.3.3* User selects "Emergency Clothing Assistance" and indicates household members (e.g., 3 adults, 2 children)  
- *1.3.4* Upon receipt of clothing, user marks the request as "Fulfilled"  

### 1.4. Seasonal Clothing Drive Notification
- *1.4.1* Navigate to Homepage → Click "Create Help Request"  
- *1.4.2* Select category → Choose "Clothing and Support"  
- *1.4.3* User signs up for "Seasonal Alerts" in their profile:
  - Winter Clothing Drive  
  - Summer Essentials  
  - Children’s Clothing  
- *1.4.4* Admins create a new drive (e.g., Summer Essentials Drive)  
- *1.4.5* User clicks the notification → redirected to Seasonal Drive page showing:
  - Duration  
  - Drop-off points  
  - Request or Donate options  
- *1.4.6* User opts to "Request Summer Clothes", selects Size L, sets need window (e.g., June 18–20)  
- *1.4.7* After the drive ends, user receives follow-up messages or surveys  

### 1.5. Tailoring
- *1.5.1* Navigate to Homepage → Click "Create Help Request"  
- *1.5.2* Select category → Choose "Clothing and Support"  
- *1.5.3* Click "Request Repair"  
- *1.5.4* User fills out:
  - Garment details (e.g., "Jacket, zipper broken")  
  - Uploads photos  
  - Selects Home Pickup or Drop Off at Partner Location  
- *1.5.5* User confirms


Many top level help categories can be further classified into sub help categories forming a small tree of help category hierarchy. To store these help category hierarchy, following proposal is made. Top level help categories get numerical numbers like 1, 2, 3 etc. Next level sub help categories get the decimal numbers e.g. 1.1, 1.2, 1.3 etc. Their sub categories get 100th numbers e.g. 1.1.1, 1.1.2, 1.1.3 etc.
 
<img width="1728" alt="Screenshot 2025-07-05 at 10 55 52 AM" src="https://github.com/user-attachments/assets/927d9ea3-b3e7-4e71-9fc3-3a8471dcd27d" />

In the above example, 1:Banking --> 1.1:Retail Banking --> 1.1.1:Accounts --> 1.1.1.1:Savings Account --> 1.1.1.1.1:Personal Savings, 1.Banking --> 1.2:Investment Banking --> 1.2.1:Corporate Finance --> 1.2.1.2:Equity Capital Markets --> 1.2.1.2.2:Follow On Offerings.
Every main or sub help category will have a unique identifier defined in our database. In memory, this can be stored as a Hashtable (Numeric id will be the key, string constant will be the value)

Parent --> child relationship of help categories is stored in a mapping table with two columns Parent and Child. This mapping table stored only the number ids e.g 1.1 --> 1.1.1, 1.1 --> 1.1.2. This means 1.1 help category has two children 1.1.1 and 1.1.2.

Database stores only the string constants. These string constants will be translated to all supported languages. In the front end, right before display, the translated strings will be sorted and displayed to the end user. 

Whenever a new request object is inserted in the Request table, we create a unique identifier using a sequence generator. In this row, we insert the request category numeric identifier e.g. 1.2.1.3.4. This row also stores all common request attributes like type, priority, status etc. 

We use another table, Request_Additional_Info_Metadata to store all the additional field information needed for this help category. The primary key of this table is request category numeric id. Two other fields contain the Name as string constant and type of each additional field as integer, string, float. By querying this table, we can get as many additional fields as needed for a given help category. Name column stores the string constants that can be translated. 

Request_Additional_Info table contains the actual values when a new help request is created for this help category. Each row in this table stores one name-value pair for each additional field of this help category. For e.g. if a help category has one additional field, this table contains the request object unique identifier, request category numeric id, name of the additional field and its value. If this help category has 5 additional fields, then this table will insert all those 5 rows.

To process any help category instance, Request micro service needs to get all the standard data from the main Request table and then look into Request_Additional_Info table for any possible additional attributes. All these additional attributes will be stored in another name-value structure and passed on to the front end.

During database instance creation, along with Request table creation, we will also create Request_Additional_Info_Metadata table. In Create New Help Request page, we use this metadata to render the required additional fields when a help category is selected in a separate section by making an API to the Request micro service. When this request instance is created, request standard values are inserted in the Request table first and use the new unique request identifier to insert the additional info in to the Request_Additional_Info table.

### Request Categories and their sub categories
Please try to insert the types in alphabetically sorted order so that it is easy to read.

* Banking
* Books
* Clothes
* College Admissions
* Cooking
* Dance
* Education
  * Elementary
  * Middle School
  * High School
  * University
* Employment
* Finance
* Food
* Gardening
* General
* Homelessness
* Housing
* Investing
* Jobs
* Legal
* Matrimonial
* Medical
  * Brain
  * Depression
  * Eye
  * Hand
  * Head
  * Leg
* Music
* Rental
* School
* Shopping
* Sports
  * Baseball
  * Basketball
  * Cricket
  * Handball
  * Jogging
  * Hockey
  * Running
  * Tennis

* Stocks
* Travel
* Tourism

