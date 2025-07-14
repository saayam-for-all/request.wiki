Date: 07/10/2025

Prepared By: Uma Rani Molleti and Sankeerth Bakki

Reviewer: Rao Bhethanabotla

Reference design: https://github.com/saayam-for-all/request/wiki/Categories-of-Help-Requests

Database Tables
1. **Help_Category**

Stores the unique identifier and string constant key for help categories.

CREATE TABLE Help_Category (
    category_id VARCHAR(50) PRIMARY KEY,-- e.g., '1', '1.1', '1.1.1'
    name VARCHAR(100) NOT NULL,-- e.g., 'BANKING', 'RETAIL_BANKING'
    path TEXT NOT NULL-- materialized path, e.g., '1/1.1/1.1.1'
);

2. **Request_Additional_Info_Metadata**

Metadata for additional fields required by each help category.

CREATE TABLE Request_Additional_Info_Metadata (
    category_id VARCHAR(50),
    field_name_key VARCHAR(100),
    field_type VARCHAR(20), -- 'string', 'int', 'float'
    PRIMARY KEY (category_id, field_name_key)
);

3. **Request_Additional_Info**

Stores the actual values for additional fields.

CREATE TABLE Request_Additional_Info (
    request_id BIGINT,
    category_id VARCHAR(50),
    field_name_key VARCHAR(100),
    field_value TEXT,
    PRIMARY KEY (request_id, field_name_key),
    FOREIGN KEY (request_id) REFERENCES Request(request_id),
    FOREIGN KEY (category_id) REFERENCES Help_Category(category_id)
);

Sample Data:

**Help_Category table:**

| category_id | string_key        | path                           | additional_info |
|-------------|-------------------|--------------------------------|-----------------|
|     1       | BANKING           | 1                              |                 |
|     1.1     | RETAIL_BANKING    | 1/1.1                          |                 |
|     1.1.1   | ACCOUNTS          | 1/1.1/1.1.1                    |                 |
|     1.1.1.1 | SAVINGS_ACCOUNT   | 1/1.1/1.1.1/1.1.1.1            |                 | 
|     1.2     | INVESTMENT_BANKING| 1/1.2                          |                 |
|     1.2.1   | CORPORATE_FINANCE | 1/1.2.1                        |                 |


**Request_Additional_Info_Metadata table:**

| category_id | field_name_key | field_type |
|-------------|----------------|------------|
|    1.1.1.1  | ACCOUNT        | string     |
|    1.1.1.1  | BALANCE        | float      |

**Request_additional_info table:**

| request_id | category_id | field_name_key | field_value |
|------------|-------------|----------------|-------------|
| 1001       | 1.1.1.1     | ACCOUNT        | SAVINGS     |
| 1001       | 1.1.1.1     | BALANCE        | 2500.75     |



