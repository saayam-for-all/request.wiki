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

<img width="651" height="516" alt="image" src="https://github.com/user-attachments/assets/438de66a-dc1c-46d7-9a3d-22e0695e2c2a" />
<img width="543" height="305" alt="image" src="https://github.com/user-attachments/assets/211596f2-00e4-4a5f-acb3-2feaee4d5753" />
