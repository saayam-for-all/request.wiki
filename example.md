Date: 07/13/2025

Prepared By: Fara Fatima and Mohammed Shariq

Reviewer: Rao Bhethanabotla

Reference design:
- https://github.com/saayam-for-all/request/wiki/Categories-of-Help-Requests
- https://github.com/saayam-for-all/request/wiki/Help-Category-System-%E2%80%93-Design-Understanding-Document-with--SampleData

Database Tables

1. Help_Category
Purpose: Defines the hierarchy of help categories using a materialized path.
Key Fields:
category_id: Hierarchical ID (e.g., 2.3.1)
string_key: Descriptive key (e.g., EMERGENCY_CLOTHING_ASSISTANCE)
path: Full path in the hierarchy (e.g., 2/2.3/2.3.1)
-- Table: Help_Category
CREATE TABLE Help_Category (
    category_id VARCHAR(50) PRIMARY KEY, -- e.g., '1', '1.1', '1.1.1'
    name VARCHAR(100) NOT NULL,          -- e.g., 'BANKING', 'RETAIL_BANKING'
    path TEXT NOT NULL                   -- materialized path, e.g., '1/1.1/1.1.1'
);

2. Request_Additional_Info_Metadata
Purpose: Metadata for dynamic fields required per category.
Key Fields:
category_id: Links to Help_Category
field_name_key: Field name (e.g., size, condition)
field_type: Data type (string, int, etc.)
-- Table: Request_Additional_Info_Metadata
CREATE TABLE Request_Additional_Info_Metadata (
    category_id VARCHAR(50),
    field_name_key VARCHAR(100),
    field_type VARCHAR(20), -- 'string', 'int', 'float'
    PRIMARY KEY (category_id, field_name_key)
);

3. Request_Additional_Info
Purpose: Stores actual values for each request’s additional fields.
Key Fields:
request_id: Unique request identifier
category_id: Category of the request
field_name_key: Field name
field_value: Actual value (e.g., L, Drop-off)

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

## Help_Category
| category_id | string_key                    | path                     |
|-------------|-------------------------------|--------------------------|
| 2           | CLOTHING_SUPPORT              | 2                        |
| 2.1         | DONATE_CLOTHES                | 2/2.1                    |
| 2.2         | BORROW_CLOTHES                | 2/2.2                    |
| 2.3         | EMERGENCY_ASSISTANCE          | 2/2.3                    |
| 2.3.1       | EMERGENCY_CLOTHING_ASSISTANCE | 2/2.3/2.3.1              |
| 2.4         | SEASONAL_DRIVE_NOTIFICATION   | 2/2.4                    |
| 2.5         | TAILORING                     | 2/2.5                    |

## Request_Additional_Info_Metadata

| category_id | field_name_key     | field_type |
|-------------|--------------------|------------|
| 2.1         | category            | string     |
| 2.1         | size                | string     |
| 2.1         | condition           | string     |
| 2.1         | image               | string     |
| 2.1         | location            | string     |
| 2.1         | drop_or_pickup      | string     |
| 2.2         | item_name           | string     |
| 2.2         | category            | string     |
| 2.2         | size                | string     |
| 2.2         | condition           | string     |
| 2.2         | quantity            | int        |
| 2.2         | image               | string     |
| 2.2         | request_type        | string     |
| 2.2         | pickup_datetime     | string     |
| 2.3.1       | num_adults          | int        |
| 2.3.1       | num_children        | int        |
| 2.4         | alert_type          | string     |
| 2.4         | size                | string     |
| 2.4         | date_range          | string     |
| 2.5         | garment_details     | string     |
| 2.5         | images              | string     |
| 2.5         | delivery_method     | string     |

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