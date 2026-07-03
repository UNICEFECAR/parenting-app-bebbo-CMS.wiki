Taxonomy is used for classifying or categorizing content. Taxonomy terms can be associated with specific content, which is useful for organizing and displaying it based on its classification.

Field tables are generated from the site configuration (`config/sync/`). The list of vocabularies for the CMS is shown below.

1. Age periods for vaccinations and health check-ups (`growth_period`)
2. Category (`category`)
3. Chatbot Category (`chatbot_category`)
4. Chatbot Child Age (`chatbot_child_age`)
5. Chatbot Subcategory (`chatbot_subcategory`)
6. Child's Age (`child_age`)
7. Child's Gender (`child_gender`)
8. Course Category (`course_category`)
9. Daily Home Screen Message Category (`daily_home_screen_message_catego`)
10. Domain of Activity (`activity_category`)
11. Growth Introductory (`growth_introductory`)
12. Growth Type (`growth_type`)
13. Keywords (`keywords`)
14. Parent's Gender (`parent_gender`)
15. Relationship to Child (`relationship_to_parent`)
16. Standard Deviation (`standard_deviation`)
17. Standard Deviation Category (`standard_deviation_category`)
18. Strings (`strings`)
19. Subcategory (`subcategory`)
20. Target Audience (`target_audience`)
21. Type of Article (`type_of_article`)
22. Type of Support (`type_of_support`)

##### Age periods for vaccinations and health check-ups (`growth_period`)
Age periods used by the Vaccinations and Health Check-ups content.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Days From|field_days_from|Integer|Number|No|No|
|Days To|field_days_to|Integer|Number|No|No|
|Short name|field_short_name|Text|Free text|No|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|
|Health Check-up/Vaccination Open|field_vaccination_opens|Integer|Number|Yes|No|

##### Category (`category`)
Thematic categories for Articles and Video Articles.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Type of Article|field_type_of_article|Entity Reference [Taxonomy]|Single Select (type_of_article)|No|No|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Chatbot Category (`chatbot_category`)
Used in FAQ content type for the purpose of chatbot.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Chatbot Child Age (`chatbot_child_age`)
Child age periods used by the chatbot.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Days From|field_days_from|Integer|Number|No|No|
|Days To|field_days_to|Integer|Number|No|No|
|Period|field_period|Text|Free text|No|No|

##### Chatbot Subcategory (`chatbot_subcategory`)
Used in FAQ content type for the purpose of chatbot.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Chatbot Category|field_chatbot_category|Entity Reference [Taxonomy]|Single Select (chatbot_category)|Yes|No|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Child's Age (`child_age`)
Child's age as per the defined age periods.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Content to be downloaded for the age bracket|field_age_bracket|Entity Reference [Taxonomy]|Multiple Select (child_age)|No|No|
|Buffers days|field_buffers_days|Integer|Number|No|No|
|Days From|field_days_from|Integer|Number|No|No|
|Days To|field_days_to|Integer|Number|No|No|
|Unique name|field_unique_name|Text|Free text|Yes|No|
|Weeks From|field_weeks_from|Integer|Number|No|No|
|Weeks To|field_weeks_to|Integer|Number|No|No|

##### Child's Gender (`child_gender`)
Child's gender - male, female.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Course Category (`course_category`)
Categories for grouping learning Courses.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Daily Home Screen Message Category (`daily_home_screen_message_catego`)
Categories for daily messages for parents.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|

##### Domain of Activity (`activity_category`)
Child development domains linked to Activities.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Growth Introductory (`growth_introductory`)
Introductory message about typical growth in a given age period.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Days From|field_days_from|Integer|Number|Yes|No|
|Days To|field_days_to|Integer|Number|Yes|No|

##### Growth Type (`growth_type`)
Weight for height/length; Weight for age. Used by the Child Growth content type.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Keywords (`keywords`)
Distinct words/terms characteristic for the content of a given article.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|

##### Parent's Gender (`parent_gender`)
Gender of a parent or a caregiver using the app, tagging category.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Relationship to Child (`relationship_to_parent`)
Relationship of the app user to the child.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Standard Deviation (`standard_deviation`)
Standardized WHO Growth charts values with standard deviations.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Child Gender|field_child_gender|Entity Reference [Taxonomy]|Single Select (child_gender)|Yes|No|
|Growth Type|field_growth_type|Entity Reference [Taxonomy]|Single Select (growth_type)|Yes|No|
|SD0|field_sd0|Decimal|Number|Yes|No|
|SD1|field_sd1|Decimal|Number|Yes|No|
|SD1neg|field_sd1neg|Decimal|Number|Yes|No|
|SD2|field_sd2|Decimal|Number|Yes|No|
|SD2neg|field_sd2neg|Decimal|Number|Yes|No|
|SD3|field_sd3|Decimal|Number|Yes|No|
|SD3neg|field_sd3neg|Decimal|Number|Yes|No|
|SD4|field_sd4|Decimal|Number|Yes|No|
|SD4neg|field_sd4neg|Decimal|Number|Yes|No|

##### Standard Deviation Category (`standard_deviation_category`)
Categories for the WHO growth chart standard deviations.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|

##### Strings (`strings`)
App interface strings managed as taxonomy terms for translation.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Unique name|field_unique_name|Text|Free text|Yes|No|

##### Subcategory (`subcategory`)
Second-level categorisation of Articles under a Category, scoped by child age.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Category|field_category|Entity Reference [Taxonomy]|Single Select (category)|Yes|Yes|
|Child's Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|Yes|
|Unique name|field_unique_name|Text|Free text|No|No|

##### Target Audience (`target_audience`)
Audience a Course or content item is intended for (eg. parents, caregivers, service providers).

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Unique name|field_unique_name|Text|Free text|No|Yes|

##### Type of Article (`type_of_article`)
Article typing used to classify Articles and Categories.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|

##### Type of Support (`type_of_support`)
Type of support required to implement an Activity.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Name|name|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
