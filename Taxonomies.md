Taxonomy is used for classifying or categorizing content, Can associate taxonomy terms with specific content, which is useful for organizing and displaying it based on its classification. 

The list of vocabulary names for the CMS is shown below. 
##### <a name="_6vf92lwwrzmb"></a>Age periods for vaccinations and health check-ups

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Short Name|Text|Free text|Yes|
|Days From|Text|Numeric|No|
|Days To|Text|Numeric|No|
|Health Check-up/Vaccination Open|Integer|Number|No|
|Unique Name|Text|Free text|No|

##### <a name="_ryw4f5ywhrdr"></a>Category 

|**Fields**|**Type**|**Usage**|
| :- | :- | :- |
|Title|Text|Free text|
|Type of Article|Entity Reference [Taxonomy]|Single Select|
|Unique Name|Text|Free text|
##### <a name="_uwceqgh4i3xa"></a>Chatbot Category
Used in FAQ content type for the purpose of chatbot

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Unique Name|Text|Free text|No|

##### <a name="_2nl03mvb966h"></a>Chatbot Child Age

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Period|Text|Free text|No|
|Days From|Text|Numeric|No|
|Days To|Text|Numeric|No|

##### <a name="_hubwueftml8z"></a>Chatbot Subcategory
Used in FAQ content type for the purpose of chatbot

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Unique Name|Text|Free text|No|
|Category|Entity Reference [Taxonomy]|Single Select|No|

##### <a name="_vws9y8wcxlz1"></a>Child's Age
Child's age as per the defined age periods

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Language|Select|Single Select|Yes|
|Days From|Text|Numeric|No|
|Days To|Text|Numeric|No|
|Content to be downloaded for the age bracket|Entity Reference [Taxonomy]|Multiple Select|No|
|Buffers days|Text|Numeric|No|
|Weeks From|Text|Numeric|No|
|Weeks To|Text|Numeric|No|
|Unique Name|Text|Free text|No|

##### <a name="_4me3bug9v16l"></a>Child's Gender
Child's gender - male, female

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Unique Name|Text|Free text|No|

##### <a name="_p9eftie7j7ac"></a>Daily Home Screen Message Category
Daily messages for parents
##### <a name="_eykde7h9cbxs"></a>Domain of Activity
Child development domains linked to Activities

|**Fields**|**Type**|**Usage**|
| :- | :- | :- |
|Unique name|Text|Free text|

##### <a name="_dkammasql4ur"></a>Growth Introductory
Introductory message about typical growth in a given age period

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Days From|Text|Numeric|No|
|Days To|Text|Numeric|No|
|Description|Long Text|Free text|No|

##### <a name="_z6uvxx2g4rr"></a>Growth Type [Child Growth Content type]
Weight for height/length; Weight for age

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Title|Text|Free text|Yes|
|Unique Name|Text|Free text|No|

##### <a name="_lz4qgzm72rqm"></a>Keywords
Distinct words/terms characteristic for a content of a given article

|**Fields**|**Type**|**Usage**|
| :- | :- | :- |
|Title|Text|Free text|

##### <a name="_ry2xmkaqn5ll"></a>Parent's Gender
Gender of a parent or a caregiver using the app, tagging category

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Unique Name|Text|Free text|No|

##### <a name="_p8zbyekjyxkd"></a>Relationship to Child

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Description|Text area|Multiple rows|Yes|
|Unique Name|Text|Free text|No|

##### <a name="_7a7ecxrii0k"></a>Standard Deviation
Standardized WHO Growth charts values with standard deviations

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Growth Type|Entity Reference [Taxonomy]|Single Select|No|
|Length/Day|Text|Free text|No|
|Child Gender|Entity Reference [Taxonomy]|Single Select|No|
|SD4neg|Text|Numeric|No|
|SD3neg|Text|Numeric|No|
|SD2neg|Text|Numeric|No|
|SD1neg|Text|Numeric|No|
|SD0|Text|Numeric|No|
|SD1|Text|Numeric|No|
|SD2|Text|Numeric|No|
|SD3|Text|Numeric|No|
|SD4|Text|Numeric|No|

##### <a name="_spfcejiz9rgh"></a>Standard Deviation Category
Standardized WHO Growth charts values with standard deviations

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Description|Text area|Multiple rows|Yes|

##### <a name="_yhr6q28aknk9"></a>Type of Support
Type of support required to implement an Activity

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|

##### Course Category
Categories for grouping learning Courses

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Unique Name|Text|Free text|No|

##### Target Audience
Audience a Course or content item is intended for (eg. parents, caregivers, service providers)

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Unique Name|Text|Free text|No|

##### Type of Article
Article typing used to classify Articles and Categories

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|

##### Subcategory
Second-level categorisation of Articles under a Category, scoped by child age

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Category|Entity Reference [Taxonomy]|Single Select|No|
|Child's Age|Entity Reference [Taxonomy]|Multiple Select|No|
|Unique Name|Text|Free text|No|

##### Strings
App interface strings managed as taxonomy terms for translation

|**Fields**|**Type**|**Usage**|**Editable**|
| :- | :- | :- | :- |
|Name|Text|Free text|Yes|
|Unique Name|Text|Free text|No|