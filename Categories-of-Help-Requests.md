This page lists all different categories of help requests that our end users might request from our application. Please try to insert the types in alphabetically sorted order so that it is easy to read.

Many top level help categories can be further classified into sub help categories forming a small tree of help category hierarchy. To store these help category hierarchy, following proposal is made. Top level help categories get numerical numbers like 1, 2, 3 etc. Next level sub help categories get the decimal numbers e.g. 1.1, 1.2, 1.3 etc. Their sub categories get 100th numbers e.g. 1.1.1, 1.1.2, 1.1.3 etc.
 
<img width="1728" alt="Screenshot 2025-07-05 at 10 55 52 AM" src="https://github.com/user-attachments/assets/927d9ea3-b3e7-4e71-9fc3-3a8471dcd27d" />

In the above example, 1:Banking --> 1.1:Retail Banking --> 1.1.1:Accounts --> 1.1.1.1:Savings Account --> 1.1.1.1.1:Personal Savings, 1.Banking --> 1.2:Investment Banking --> 1.2.1:Corporate Finance --> 1.2.1.2:Equity Capital Markets --> 1.2.1.2.2:Follow On Offerings.

Every main or sub help category will have a unique identifier defined in our database. Their parent --> child relationship is stored in a mapping table with two columns Parent and Child. Database stores only the string constants. These string constants will be translated to all supported languages. In the front end, right before display, the translated strings will be sorted and displayed to the end user. 

### Request Categories and their sub categories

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

