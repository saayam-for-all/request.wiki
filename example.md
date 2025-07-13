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