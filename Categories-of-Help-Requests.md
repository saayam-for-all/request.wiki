This page lists all different categories of help requests that our end users might request from our application. 

**Date:** 07/13/2025

**Prepared By:** Mohammed Shariq and Fara Fatima

**Reviewer:** Rao Bhethanabotla

## Reference Design

1. [Categories of Help Requests](https://github.com/saayam-for-all/request/wiki/Categories-of-Help-Requests)  
2. [Help Category System – Design Understanding Document with Sample Data](https://github.com/saayam-for-all/request/wiki/Help-Category-System-%E2%80%93-Design-Understanding-Document-with--SampleData)

---

## Database Tables

### 1. `Help_Category`

**Purpose:**  
Defines the hierarchy of help categories using a materialized path.

**Key Fields:**
- `category_id`: Hierarchical ID (e.g., `2.3.1`)
- `string_key` (`name`): Descriptive key (e.g., `EMERGENCY_CLOTHING_ASSISTANCE`)
- `description`: Brief purpose or goal of the category
- `path`: Full path in the hierarchy (e.g., `2/2.3/2.3.1`)

**SQL Definition:**
```sql
-- Table: Help_Category
CREATE TABLE Help_Category (
    category_id VARCHAR(50) PRIMARY KEY,           -- e.g., '1', '1.1', '1.1.1'
    name VARCHAR(100) NOT NULL,                    -- string_key, e.g., 'DONATE_CLOTHES'
    description TEXT NOT NULL,                     -- purpose or goal of the category
    path TEXT NOT NULL                             -- materialized path, e.g., '1/1.1/1.1.1'
);
```

### 2. `Request_Additional_Info_Metadata`
**Purpose:**  
Stores metadata definitions for dynamic fields required per help category.

**Key Fields:**

- `category_id`: Links to `Help_Category`
- `field_name_key`: Field name (e.g., `size`, `condition`)
- `field_type`: Data type (e.g., `string`, `int`, `float`)
- `status`: Indicates whether the field is currently in use (`active` or `inactive`)

**SQL Definition:**
```sql
-- Table: Request_Additional_Info_Metadata
CREATE TABLE Request_Additional_Info_Metadata (
    category_id VARCHAR(50),
    field_name_key VARCHAR(100),
    field_type VARCHAR(20),         -- 'string', 'int', 'float'
    status VARCHAR(10) DEFAULT 'active', -- 'active' or 'inactive'
    PRIMARY KEY (category_id, field_name_key)
);
```

### 3. `Request_Additional_Info`
**Purpose:**  
Stores the actual field values submitted by users for each request.

**Key Fields:**

- `request_id`: Unique identifier for the request

- `category_id`: Category of the request (foreign key to Help_Category)

- `field_name_key`: Field name from metadata

- `field_value`: Actual user input (e.g., L, Drop-off)

SQL Definition:
```sql
-- Table: Request_Additional_Info
CREATE TABLE Request_Additional_Info (
    request_id BIGINT,
    category_id VARCHAR(50),
    field_name_key VARCHAR(100),
    field_value TEXT,
    PRIMARY KEY (request_id, field_name_key),
    FOREIGN KEY (request_id) REFERENCES Request(request_id),
    FOREIGN KEY (category_id) REFERENCES Help_Category(category_id)
);
```

# 🧭 Help Categories – Overview

## 🥝 Food & Essentials

The **Food & Essentials** category helps users access food support, nutrition assistance, and basic grocery services through community volunteers or public resources. It includes subcategories for locating food banks, requesting grocery deliveries, or receiving cooking guidance.

## 👕 Clothing and Support

The **Clothing and Support** category offers a community-driven platform where users can **donate, borrow, repair, or request clothing assistance**. It addresses both regular and emergency needs through well-defined subcategories and workflows.

## 🏠 Housing Assistance

The **Housing Assistance** category supports users with a variety of housing-related needs, including **finding a roommate, renting guidance, home setup support, repairs, moving assistance**, and more. It offers both **remote** and **in-person** support through a structured request and volunteer matching system.

## 🎓 Education & Career Support

The **Education & Career Support** category empowers users by connecting them with volunteers who provide remote guidance for college applications, SOP and essay reviews, academic tutoring, and career preparation, including study group formation. All support is offered by vetted, non-commercial volunteers.

## 🩺 Healthcare & Wellness

The **Healthcare & Wellness** category helps users navigate basic health and wellness needs through safe, accessible, and non-clinical volunteer assistance. It includes medical navigation support, over-the-counter medicine pickup and delivery, mental wellness resources, appointment reminders, and general health education.

## 👵 Elderly & Community Support

The **Elderly & Community Support** category provides non-medical assistance for seniors, including help with daily tasks, transportation, tech setup, meal support, and social connection—offered by trusted, trained volunteers through remote or in-person channels.

---

## Help_Category

| category_id   | string_key                    | additional_info                                                                                               | path                     | release |
|---------------|-------------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------|---------|
| 0.0.0.0.0     | GENERAL_CATEGORY              | A general or fallback category used when no specific match is available.                                      | 0.0.0.0.0                | 0.5 MVP  |
| 1             | FOOD_AND_ESSENTIALS_SUPPORT   | Parent category for all food and basic essentials-related assistance.                                         | 1                        | 0.5 MVP  |
| 1.1           | FOOD_ASSISTANCE               | Help users find food banks, pantries, and government meal programs.                                           | 1/1.1                    | 0.5 MVP  |
| 1.2           | GROCERY_SHOPPING_AND_DELIVERY| Request help with grocery shopping and doorstep delivery by volunteers.                                       | 1/1.2                    | 0.5 MVP  |
| 1.3           | COOKING_HELP                  | Users can request help from volunteers to assist with basic cooking and kitchen tasks.                        | 1/1.3                    | 0.5 MVP  |
| 2             | CLOTHING_SUPPORT              | Parent category for all clothing-related assistance and services.                                             | 2                        | 0.5 MVP  |
| 2.1           | DONATE_CLOTHES                | Allow users (donors) to donate clothes based on their location.                                               | 2/2.1                    | 0.5 MVP  |
| 2.2           | BORROW_CLOTHES                | Allow users to borrow clothes easily via the platform.                                                        | 2/2.2                    | 0.5 MVP  |
| 2.3           | EMERGENCY_ASSISTANCE          | Subcategory for emergency needs including clothing, food, and shelter during crises.                          | 2/2.3                    | 0.5 MVP  |
| 2.3.1         | EMERGENCY_CLOTHING_ASSISTANCE | Enable users in crisis situations (e.g., natural disasters, sudden displacement) to request clothing help.    | 2/2.3/2.3.1              | 0.5 MVP  |
| 2.4           | SEASONAL_DRIVE_NOTIFICATION   | Notify users when seasonal clothing drives are active, allowing them to donate or request items.              | 2/2.4                    | 0.5 MVP  |
| 2.5           | TAILORING                     | Users can request clothing repair (e.g., seams, zippers) via volunteers or local tailoring partners.          | 2/2.5                    | 0.5 MVP  |
| 3             | HOUSING_SUPPORT               | Parent category for all housing-related assistance and services.                                              | 3                        | 0.5 MVP  |
| 3.1           | FIND_A_ROOMMATE               | Help users find compatible roommates by posting listings or providing compatibility guidance.                 | 3/3.1                    | 0.5 MVP  |
| 3.2           | RENTING_SUPPORT               | Assist with understanding rental agreements, finding rental listings, and navigating tenant rights.           | 3/3.2                    | 0.5 MVP  |
| 3.3           | HOUSEHOLD_ITEM_EXCHANGE       | Help users buy or sell secondhand furniture and home essentials (remote).                                     | 3/3.3                    | 0.5 MVP  |
| 3.4           | MOVING_ASSISTANCE             | In-person support for packing, sorting, or organizing small items during a move.                              | 3/3.4                    | 0.5 MVP  |
| 3.5           | CLEANING_HELP                 | In-person support for light cleaning tasks such as dusting, sweeping, and tidying common areas.               | 3/3.5                    | 0.5 MVP  |
| 3.6           | HOME_REPAIR_SUPPORT           | Support for non-urgent minor repairs like furniture fixes, plumbing, or appliance help.                       | 3/3.6                    | 0.5 MVP  |
| 3.7           | UTILITIES_SETUP               | Assistance setting up internet, electricity, water, and other services during a move-in.                      | 3/3.7                    | 0.5 MVP  |
| 4             | EDUCATION_CAREER_SUPPORT      | Parent category for education and career-related help.                                                        | 4                        | 0.5 MVP  |
| 4.1           | COLLEGE_APPLICATION_HELP      | Guidance for navigating college application tasks.                                                            | 4/4.1                    | 0.5 MVP  |
| 4.2           | SOP_ESSAY_REVIEW              | Review and feedback on SOPs, essays, and academic statements.                                                 | 4/4.2                    | 0.5 MVP  |
| 4.3           | TUTORING                      | Academic tutoring for specific subjects or standardized tests.                                                | 4/4.3                    | 0.5 MVP  |
| 5             | HEALTHCARE_WELLNESS_SUPPORT   | Parent category for health-related assistance and non-clinical wellness support.                              | 5                        | 0.5 MVP  |
| 5.1           | MEDICAL_NAVIGATION            | Help users find appropriate professionals or clinics.                                                         | 5/5.1                    | 0.5 MVP  |
| 5.2           | MEDICINE_DELIVERY             | Assist with OTC medication pickup or pharmacy navigation.                                                     | 5/5.2                    | 0.5 MVP  |
| 5.3           | MENTAL_WELLBEING_SUPPORT      | Access general mental health resources or referrals.                                                          | 5/5.3                    | 0.5 MVP  |
| 5.4           | MEDICATION_REMINDERS          | Set up non-clinical reminders for OTC medication or supplements.                                              | 5/5.4                    | 0.5 MVP  |
| 5.5           | HEALTH_EDUCATION_GUIDANCE     | Wellness awareness on hygiene, sleep, nutrition, etc.                                                         | 5/5.5                    | 0.5 MVP  |
| 6             | ELDERLY_SUPPORT               | Parent category for elderly and community-related support.                                                    | 6                        | 0.5 MVP  |
| 6.1           | SENIOR_LIVING_RELOCATION      | Help seniors find housing and assist with the moving process.                                                 | 6/6.1                    | 0.5 MVP  |
| 6.2           | DIGITAL_SUPPORT_FOR_SENIORS   | Support with using phones, tablets, and apps.                                                                 | 6/6.2                    | 0.5 MVP  |
| 6.3           | MEDICAL_HELP                  | Medication reminders or health device setup (non-clinical).                                                   | 6/6.3                    | 0.5 MVP  |
| 6.4           | ERRANDS_TRANSPORTATION        | Assistance with errands or transport to appointments.                                                         | 6/6.4                    | 0.5 MVP  |
| 6.5           | SOCIAL_CONNECTION             | Companionship and social activities (calls, walks, games).                                                    | 6/6.5                    | 0.5 MVP  |
| 6.6           | MEAL_SUPPORT                  | Help cooking meals or prepping food based on dietary needs.                                                   | 6/6.6                    | 0.5 MVP  |

## Request_Additional_Info_Metadata

| category_id | field_name_key     | field_type | status  |
|-------------|--------------------|------------|---------|
| 1.1.A | preferred_meal_type | string | active |
| 1.1.B | dietary_restrictions | string | active |
| 1.1.C | household_size | int | active |
| 1.2.A | grocery_list | string | active |
| 1.2.B | delivery_address | string | active |
| 1.2.C | preferred_time | string | active |
| 1.2.D | payment_method | string | active |
| 1.3.A | cooking_task | string | active |
| 1.3.B | recipe_preference | string | active |
| 1.3.C | kitchen_equipment | string | active |
| 2.1.A | category | string | active |
| 2.1.B | size | string | active |
| 2.1.C | condition | string | active |
| 2.1.D | image | string | active |
| 2.1.E | location | string | active |
| 2.1.F | drop_or_pickup | string | active |
| 2.2.A | item_name | string | active |
| 2.2.B | category | string | active |
| 2.2.C | size | string | active |
| 2.2.D | condition | string | active |
| 2.2.E | quantity | int | active |
| 2.2.F | image | string | active |
| 2.2.G | request_type | string | active |
| 2.2.H | pickup_datetime | string | active |
| 2.3.1.A | num_adults | int | active |
| 2.3.1.B | num_children | int | active |
| 2.4.A | alert_type | string | active |
| 2.4.B | size | string | active |
| 2.4.C | date_range | string | active |
| 2.5.A | garment_details | string | active |
| 2.5.B | images | string | active |
| 2.5.C | delivery_method | string | active |
| 3.1.A | city_zip_code | string | active |
| 3.1.B | rent_range | string | active |
| 3.1.C | property_type | string | active |
| 3.1.D | house_type | string | active |
| 3.1.E | agreement_type | string | active |
| 3.1.F | roommate_preferences | string | active |
| 3.1.G | additional_room_criteria | string | active |
| 3.1.H | availability_timeline | string | active |
| 3.2.A | document_uploaded | string | active |
| 3.2.B | help_type | string | active |
| 3.2.C | concerns | string | active |
| 3.2.D | urgency | string | active |
| 3.3.A | item_type | string | active |
| 3.3.B | listing_link | string | active |
| 3.4.A | move_in_address | string | active |
| 3.4.B | support_type | string | active |
| 3.4.C | special_needs | string | active |
| 3.4.D | num_helpers | int | active |
| 3.4.E | time_slot | string | active |
| 3.5.A | cleaning_area | string | active |
| 3.5.B | cleaning_type | string | active |
| 3.6.A | repair_type | string | active |
| 3.6.B | issue_description | string | active |
| 3.7.A | utility_type | string | active |
| 3.7.B | move_in_date | string | active |
| 3.7.C | location | string | active |
| 4.1.A | application_area | string | active |
| 4.1.B | uploaded_documents | string | active |
| 4.1.C | preferred_timeline | string | active |
| 4.2.A | document_type | string | active |
| 4.2.B | feedback_type | string | active |
| 4.2.C | deadline | string | active |
| 4.3.A | subject | string | active |
| 4.3.B | grade_level | string | active |
| 4.3.C | tutoring_mode | string | active |
| 4.3.D | availability | string | active |
| 5.1.A | location | string | active |
| 5.1.B | urgency_level | string | active |
| 5.1.C | accessibility_needs | string | active |
| 5.1.D | consultation_method | string | active |
| 5.2.A | delivery_type | string | active |
| 5.2.B | item_list | string | active |
| 5.2.C | address | string | active |
| 5.2.D | delivery_time | string | active |
| 5.3.A | help_type | string | active |
| 5.3.B | appointment_method | string | active |
| 5.3.C | zip_code | string | active |
| 5.3.D | provider_type | string | active |
| 5.4.A | reminder_method | string | active |
| 5.4.B | reminder_time | string | active |
| 5.4.C | repetition_schedule | string | active |
| 5.4.D | duration | string | active |
| 5.5.A | education_topic | string | active |
| 5.5.B | preferred_format | string | active |
| 6.1.A | preferred_location | string | active |
| 6.1.B | budget_range | string | active |
| 6.1.C | facility_type | string | active |
| 6.1.D | move_timeline | string | active |
| 6.1.E | amenities | string | active |
| 6.1.F | move_date | string | active |
| 6.1.G | move_address | string | active |
| 6.1.H | destination_address | string | active |
| 6.1.I | items_to_move | string | active |
| 6.1.J | assistance_type | string | active |
| 6.2.A | device_type | string | active |
| 6.2.B | device_brand | string | active |
| 6.2.C | tech_help_type | string | active |
| 6.3.A | medication_count | int | active |
| 6.3.B | reminder_type | string | active |
| 6.3.C | setup_mode | string | active |
| 6.3.D | health_device_type | string | active |
| 6.4.A | errand_type | string | active |
| 6.4.B | pickup_location | string | active |
| 6.4.C | delivery_location | string | active |
| 6.4.D | trip_type | string | active |
| 6.4.E | transport_mode | string | active |
| 6.4.F | accessibility_needs | string | active |
| 6.4.G | appointment_type | string | active |
| 6.4.H | scheduling_mode | string | active |
| 6.5.A | social_activity | string | active |
| 6.5.B | social_frequency | string | active |
| 6.6.A | meal_help_type | string | active |
| 6.6.B | meal_location | string | active |
| 6.6.C | dietary_preferences | string | active |
| 6.6.D | meal_schedule | string | active |


## 

## Request_Additional_Info

| request_id | category_id | field_name_key     | field_value                      |
|------------|-------------|--------------------|----------------------------------|
| 3001 | 1.1 | preferred_meal_type | Vegetarian |
| 3001 | 1.1 | dietary_restrictions | Gluten-Free |
| 3001 | 1.1 | household_size | 4 |
| 3002 | 1.2 | grocery_list | Rice, Milk, Eggs |
| 3002 | 1.2 | delivery_address | 15 Willow Street, Apt 102 |
| 3002 | 1.2 | preferred_time | 2025-07-18 11:00 AM |
| 3002 | 1.2 | payment_method | Prepaid Voucher |
| 3003 | 1.3 | cooking_task | Chopping and boiling vegetables |
| 3003 | 1.3 | recipe_preference | Indian Curry |
| 3003 | 1.3 | kitchen_equipment | Stove, Pot, Knife |
| 2001       | 2.1         | category           | Winter Jackets                   |
| 2001       | 2.1         | size               | L                                |
| 2001       | 2.1         | condition          | Gently Used                      |
| 2001       | 2.1         | image              | winter_jacket.jpg                |
| 2001       | 2.1         | location           | 5th Street Shelter               |
| 2001       | 2.1         | drop_or_pickup     | Drop-off                         |
| 2002       | 2.2         | item_name          | Boy’s Hoodie                     |
| 2002       | 2.2         | category           | Kids                             |
| 2002       | 2.2         | size               | M                                |
| 2002       | 2.2         | condition          | New                              |
| 2002       | 2.2         | quantity           | 2                                |
| 2002       | 2.2         | image              | hoodie_kids.jpg                  |
| 2002       | 2.2         | request_type       | Borrow temporarily               |
| 2002       | 2.2         | pickup_datetime    | 2025-07-20 10:30 AM              |
| 2003       | 2.3.1       | num_adults         | 2                                |
| 2003       | 2.3.1       | num_children       | 3                                |
| 2004       | 2.4         | alert_type         | Summer Essentials                |
| 2004       | 2.4         | size               | L                                |
| 2004       | 2.4         | date_range         | 2025-08-10 to 2025-08-12         |
| 2005       | 2.5         | garment_details    | Jacket, zipper broken            |
| 2005       | 2.5         | images             | zipper_issue.jpg                 |
| 2005       | 2.5         | delivery_method    | Home Pickup                      |
| 3001 | 3.1 | city_zip_code | 90210 |
| 3001 | 3.1 | rent_range | $700 - $1000 |
| 3001 | 3.1 | roommate_preferences | Pet Friendly, Quiet Hours |
| 3002 | 3.2 | help_type | Understand tenant rights |
| 3002 | 3.2 | document_uploaded | lease_agreement.pdf |
| 3003 | 3.3 | item_type | Dining Table |
| 3003 | 3.3 | listing_link | furniture-sale-listing.com/123 |
| 3004 | 3.4 | move_in_address | 456 Oak Avenue |
| 3004 | 3.4 | support_type | Lifting Boxes |
| 3004 | 3.4 | time_slot | Morning |
| 3005 | 3.6 | repair_type | Plumbing |
| 3005 | 3.6 | issue_description | Leaky faucet in kitchen |
| 3006 | 3.7 | utility_type | Electricity |
| 3006 | 3.7 | move_in_date | 2025-08-01 |
| 4001 | 4.1 | application_area | Resume Building |
| 4001 | 4.1 | uploaded_documents | resume_draft.pdf |
| 4001 | 4.1 | preferred_timeline | Within a week |
| 4002 | 4.2 | document_type | SOP |
| 4002 | 4.2 | feedback_type | Full Review |
| 4002 | 4.2 | deadline | 2025-08-01 |
| 4003 | 4.3 | subject | Math |
| 4003 | 4.3 | grade_level | High School |
| 4003 | 4.3 | tutoring_mode | Video Call |
| 4003 | 4.3 | availability | Evenings, IST |
| 5001 | 5.1 | location | New York, 10001 |
| 5001 | 5.1 | consultation_method | Video Call |
| 5001 | 5.1 | urgency_level | Soon |
| 5002 | 5.2 | delivery_type | OTC Pickup |
| 5002 | 5.2 | item_list | Vitamin C, Cough Syrup |
| 5002 | 5.2 | address | 10 Elm Street |
| 5002 | 5.2 | delivery_time | 2 PM - 5 PM |
| 5003 | 5.3 | help_type | Self-Help Resources |
| 5004 | 5.4 | reminder_method | SMS |
| 5004 | 5.4 | reminder_time | 9 AM, 9 PM |
| 5004 | 5.4 | repetition_schedule | Twice Daily |
| 5004 | 5.4 | duration | 7 Days |
| 5005 | 5.5 | education_topic | Nutrition Basics |
| 5005 | 5.5 | preferred_format | PDF Booklet |
| 5001 | 6.1 | preferred_location | San Jose, CA |
| 5001 | 6.1 | facility_type | Assisted Living |
| 5001 | 6.1 | amenities | Private Rooms, Meal Plans |
| 5002 | 6.2 | tech_help_type | WhatsApp video call setup |
| 5002 | 6.2 | device_type | Android Tablet |
| 5003 | 6.3 | medication_count | 3 |
| 5003 | 6.3 | reminder_type | Phone call |
| 5004 | 6.4 | errand_type | Grocery shopping |
| 5004 | 6.4 | pickup_location | 123 Main Street |
| 5004 | 6.4 | delivery_location | 456 Oak Ave |
| 5005 | 6.5 | social_activity | Phone chat |
| 5005 | 6.5 | social_frequency | Weekly |
| 5006 | 6.6 | meal_help_type | Cooking together |
| 5006 | 6.6 | dietary_preferences | Vegetarian |





## 1.0 MVP Supported Help Request Categories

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

