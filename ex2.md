## Reference Design

1. [Categories of Help Requests](https://github.com/saayam-for-all/request/wiki/Categories-of-Help-Requests)  
2. [Help Category System – Design Understanding Document with Sample Data](https://github.com/saayam-for-all/request/wiki/Help-Category-System-%E2%80%93-Design-Understanding-Document-with--SampleData)

---

## Database Tables

### 1. Help_Category

*Purpose:*  
Defines the hierarchy of help categories using a materialized path.

*Key Fields:*
- category_id: Hierarchical ID (e.g., 2.3.1)
- string_key: Descriptive key (e.g., EMERGENCY_CLOTHING_ASSISTANCE)
- path: Full path in the hierarchy (e.g., 2/2.3/2.3.1)

*SQL Definition:*
```sql
-- Table: Help_Category
CREATE TABLE Help_Category (
    category_id VARCHAR(50) PRIMARY KEY, -- e.g., '1', '1.1', '1.1.1'
    name VARCHAR(100) NOT NULL,          -- e.g., 'BANKING', 'RETAIL_BANKING'
    path TEXT NOT NULL                   -- materialized path, e.g., '1/1.1/1.1.1'
);
```

2. Request_Additional_Info_Metadata
Purpose:
Stores metadata definitions for dynamic fields required per help category.

Key Fields:

category_id: Links to Help_Category

field_name_key: Field name (e.g., size, condition)

field_type: Data type (e.g., string, int, float)

SQL Definition:

sql
Copy
Edit
-- Table: Request_Additional_Info_Metadata
CREATE TABLE Request_Additional_Info_Metadata (
    category_id VARCHAR(50),
    field_name_key VARCHAR(100),
    field_type VARCHAR(20), -- 'string', 'int', 'float'
    PRIMARY KEY (category_id, field_name_key)
);
3. Request_Additional_Info
Purpose:
Stores the actual field values submitted by users for each request.

Key Fields:

request_id: Unique identifier for the request

category_id: Category of the request (foreign key to Help_Category)

field_name_key: Field name from metadata

field_value: Actual user input (e.g., L, Drop-off)

SQL Definition:

sql
Copy
Edit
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