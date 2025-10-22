# Create Help Request
 Endpoint: `POST /requests/v0.0.1/requests/{requesterId}`

Purpose: Creates a help request either for the user or on behalf of someone else (guest)

### \# Request Body Field Descriptions

# 

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| requesterId | String | ✅ | ID of the volunteer creating the request |
| requestSubject | String | ✅ | Short title for the request (max 125 chars) |
| requestDescription | String | ✅ | Detailed explanation of the request (max 255 chars) |
| audioRequestDescription | String | ❌ | Optional transcription or summary (max 255 chars) |
| requestLocation | String | ✅ | Location where help is needed (max 125 chars) |
| submittedAt | ZonedDateTime (ISO) | ✅ | Time when the request is submitted |
| servicedAt | ZonedDateTime (ISO) | ❌ | Expected time of service (optional) |
| lastUpdatedAt | ZonedDateTime (ISO) | ❌ | Optional last update timestamp |
| isLeadVolunteer | Integer | ✅ | 0 = NO, 1 = YES |
| requestStatus.requestStatusId | Integer | ✅ | Enum: 0 = CREATED, 1 = MATCHING VOLUNTEER, etc. (see below) |
| requestPriority.requestPriorityId | Integer | ✅ | Enum: 0 = LOW, 1 = MEDIUM, 2 = HIGH, 3 = CRITICAL |
| requestType.requestTypeId | Integer | ✅ | Enum: 0 = INPERSON, 1 = REMOTE |
| helpCategory.catId | Integer or String | ✅ | Help category ID (1, 1.1, etc.) |
| requestFor.requestForId | Integer | ✅ | Enum: 0 = SELF, 1 = OTHER |
| guestDetails | Object | ✅ if requestForId = 1 | Must be provided if request is for OTHER. Null or omitted otherwise. |

* * *

### \# Guest Details (Nested Object)

# 

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reqFname | String | ✅ | First name of guest |
| reqLname | String | ✅ | Last name of guest |
| reqEmail | String | ✅ | Email of guest (valid format) |
| reqPhone | String | ✅ | Phone number of guest |
| reqAge | Integer | ❌ | Optional age of guest |
| reqGender | String | ❌ | Gender (e.g. FEMALE, MALE, NON-BINARY) |
| reqPrefLang | String | ❌ | Preferred language (e.g. "Bengali") |

* * *

###   

# Enum Mappings
 Endpoint: `GET /requests/v0.0.1/enums`

#### `requestForId`

# 

| Value | Meaning |
| --- | --- |
| 0 | SELF |
| 1 | OTHER |

#### `requestPriorityId`

# 

| Value | Meaning |
| --- | --- |
| 0 | LOW |
| 1 | MEDIUM |
| 2 | HIGH |
| 3 | CRITICAL |

#### `requestStatusId`

# 

| Value | Meaning |
| --- | --- |
| 0 | CREATED |
| 1 | MATCHING VOLUNTEER |
| 2 | MANAGED |
| 3 | RESOLVED |
| 4 | CANCELLED |
| 5 | DELETED |

#### `requestTypeId`

# 

| Value | Meaning |
| --- | --- |
| 0 | INPERSON |
| 1 | REMOTE |


# Help Categories
###   
| Endpoint | Purpose | Response Type |
| --- | --- | --- |
| GET /requests/v0.0.1/helpCategories | Hierarchical tree of all categories | List<HelpCategoryDto> |
| GET /requests/v0.0.1/helpCategories/parent/{parentId} | Direct child mappings | List<HelpCategoryMapDto> |
| GET /requests/v0.0.1/helpCategories/{catId} | Get categories by ID | List<HelpCategory> |
| GET /requests/v0.0.1/helpCategories/categoryMap | Full map of parent → child | Map<String, List<String>> |