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


# 👕 Clothing and Support – Overview

The **Clothing and Support** category offers a community-driven platform where users can **donate, borrow, repair, or request clothing assistance**. It addresses both regular and emergency needs through well-defined subcategories and workflows.

---

## Help_Category

| category_id   | string_key                    | additional_info                                                                                               | path                     |
|---------------|-------------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------|
| 0.0.0.0.0     | GENERAL_CATEGORY              | A general or fallback category used when no specific match is available.| 0.0.0.0.0                |
| 2             | CLOTHING_SUPPORT              | Parent category for all clothing-related assistance and services.                                             | 2                        |
| 2.1           | DONATE_CLOTHES                | Allow users (donors) to donate clothes based on their location.                                               | 2/2.1                    |
| 2.2           | BORROW_CLOTHES                | Allow users to borrow clothes easily via the platform.                                                        | 2/2.2                    |
| 2.3           | EMERGENCY_ASSISTANCE          | Subcategory for emergency needs including clothing, food, and shelter during crises.                          | 2/2.3                    |
| 2.3.1         | EMERGENCY_CLOTHING_ASSISTANCE | Enable users in crisis situations (e.g., natural disasters, sudden displacement) to request clothing help.    | 2/2.3/2.3.1              |
| 2.4           | SEASONAL_DRIVE_NOTIFICATION   | Notify users when seasonal clothing drives are active, allowing them to donate or request items.              | 2/2.4                    |
| 2.5           | TAILORING                     | Users can request clothing repair (e.g., seams, zippers) via volunteers or local tailoring partners.          | 2/2.5                    |


## Request_Additional_Info_Metadata

| category_id | field_name_key     | field_type | status  |
|-------------|--------------------|------------|---------|
| 2.1         | category            | string     | active  |
| 2.1         | size                | string     | active  |
| 2.1         | condition           | string     | active  |
| 2.1         | image               | string     | active  |
| 2.1         | location            | string     | active  |
| 2.1         | drop_or_pickup      | string     | active  |
| 2.2         | item_name           | string     | active  |
| 2.2         | category            | string     | active  |
| 2.2         | size                | string     | active  |
| 2.2         | condition           | string     | active  |
| 2.2         | quantity            | int        | active  |
| 2.2         | image               | string     | active  |
| 2.2         | request_type        | string     | active  |
| 2.2         | pickup_datetime     | string     | active  |
| 2.3.1       | num_adults          | int        | active  |
| 2.3.1       | num_children        | int        | active  |
| 2.4         | alert_type          | string     | active  |
| 2.4         | size                | string     | active  |
| 2.4         | date_range          | string     | active  |
| 2.5         | garment_details     | string     | active  |
| 2.5         | images              | string     | active  |
| 2.5         | delivery_method     | string     | active  |
## 

## Request_Additional_Info

| request_id | category_id | field_name_key     | field_value                      |
|------------|-------------|--------------------|----------------------------------|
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