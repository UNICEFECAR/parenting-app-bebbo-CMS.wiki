This section details the different content types used in the CMS and their structures.

List of content types 

1. Article
1. Basic pages
1. Child Development
1. Child Growth
1. Course
1. Courses Module
1. Daily Homescreen
1. FAQ
1. Games
1. Guide
1. Health Check-ups
1. Linked Pages
1. Milestone
1. Pregnancy Weekly Overview
1. Quiz
1. Quiz Questions
1. Vaccinations
1. Video Article

##### <a name="_b8q0nq7qwmz3"></a>Article
Articles grouped in thematic categories providing information and advice for parents.

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Body|Long Text|Basic HTML Formatting|Yes| |Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Category|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Child Age|Entity Reference [Taxonomy]|Multiple Select|No|Required Field|No|
|Child Gender|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Parent Gender|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Keywords|Entity Reference [Taxonomy]|Multiple Select|Yes| |Yes|
|Cover Image|Media Reference|Single|Yes|Required Field|Yes|
|Related Articles|Entity Reference [Content]|Multiple Select|No| |No|
|Related Video Article|Entity Reference [Content]|Multiple Select|Yes| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Premature Content|Checkbox|Single|Yes| |Yes|
|Australian Article|Checkbox|Single|No| |No|
|References and comments|Long Text|Basic HTML Formatting|Yes| |Yes|
|Mandatory Content|Checkbox|Single|No| |No|
|Pre-Populated|Checkbox|Single|No| |Yes|
|Subcategory|Entity Reference [Taxonomy]|Single Select|No| |No|
|Type of Article|Entity Reference [Taxonomy]|Single Select|No| |No|
|Target Audience|Entity Reference [Taxonomy]|Multiple Select|No| |No|
|Generic Content|Checkbox|Single|No| |No|
|Do not feature|Checkbox|Single|No| |No|
|Meta keywords|Long Text|Plain text|Yes| |Yes|
|Moderation State|Select|Single Select|Yes| |Yes|

##### <a name="_b7qq82eqrvtv"></a>Basic pages
Pages containing information like Terms and Conditions, About Us & Privacy Policy

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Body|Long Text|Basic HTML Formatting|Yes| |Yes|
|Mandatory Content|Checkbox|Single|No| |Yes|
|Licensed Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Meta tags|Metatag|SEO metadata|Yes| |Yes|
|Moderation State|Select|Single Select|Yes| |Yes|

##### <a name="_5o5m5iegvv0k"></a>Child Development – Age Periods
Features key development article for each age period

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Short description|Entity Reference [Content]|Text area|No| |No|
|Child Age|Entity Reference [Taxonomy]|Multiple Select|No|Required Field|No|
|Pinned Video Article for Boy Baby|Entity Reference [Content]|Single Select|No|Required Field|Yes|
|Pinned Video Article for Girl Baby|Entity Reference [Content]|Single Select|No|Required Field|Yes|
|Milestone Instructions|Long Text|Basic HTML Formatting|Yes| |Yes|
|Child Age (Activities)|Entity Reference [Taxonomy]|Multiple Select|No| |No|
|Home Message Before Start|Number|Decimal|No| |No|
|Home Message Before End|Number|Decimal|No| |No|
|Home Message After Start|Number|Decimal|No| |No|
|Home Message After End|Number|Decimal|No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Mandatory Content|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|

##### <a name="_vqj2kwwf69vu"></a>Child Growth – Age Periods
Growth scenario corresponding to measures of weight and height/length in relation to WHO Growth charts

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Growth Type|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Standard Deviation|Entity Reference [Taxonomy]|Single Select|No|Required Field|Yes|
|Child Age|Entity Reference [Taxonomy]|Multiple Select|No|Required Field|No|
|Description|Long Text|Basic HTML Formatting|Yes| |Yes|
|Pinned Articles|Entity Reference [Content]|Multiple Select|No|Required Field|No|
|Pinned Video Articles|Entity reference| |No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Mandatory Content|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|

##### Course
Learning courses for service providers, parents and caregivers created by grouping course modules.

|**Fields**|**Type**|**Usage**|**Required**|**Translate Field**|
| :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Yes|
|Description|Long Text|Basic HTML Formatting|No|Yes|
|Cover Image|Media Reference|Single|Yes|Yes|
|Child Age|Entity Reference [Taxonomy]|Multiple Select|Yes|Yes|
|Course Category|Entity Reference [Taxonomy]|Single Select|No|Yes|
|Target Audience|Entity Reference [Taxonomy]|Single Select|No|Yes|
|Modules|Entity Reference [Content: Courses Module]|Multiple Select|No|Yes|
|Number of modules|Integer|Number|No|Yes|
|Module numbering style|Select|Single Select|No|Yes|
|Modules unlock after completing previous|Checkbox|Single|No|Yes|
|Final assessment|Entity Reference [Content: Quiz]|Single Select|No|Yes|
|Certificate|Media Reference|Single|No|Yes|
|Course Duration|Integer|Number|No|Yes|
|Course Expiry|Date|Date picker|No|Yes|
|Course Link|Text|Free text|No|Yes|
|Feedback required|Checkbox|Single|No|Yes|
|Feedback question|Text|Free text|No|Yes|
|Licensed Content|Checkbox|Single|No|No|
|References and Comments|Long Text|Basic HTML Formatting|No|Yes|
|Moderation State|Select|Single Select|Yes|Yes|

##### Courses Module
Modules created by grouping content (eg. articles, games, video articles) together.

|**Fields**|**Type**|**Usage**|**Required**|**Translate Field**|
| :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Yes|
|Module Title|Text|Free text|No|Yes|
|Course Content|Entity Reference [Content]|Multiple Select|No|Yes|
|Numbering style|Select|Single Select|No|No|
|Optional module|Checkbox|Single|No|Yes|
|Resource File (External)|Link|URL Link|No|Yes|
|Resource File (Internal)|Media Reference|Single|No|Yes|
|Moderation State|Select|Single Select|Yes|Yes|

##### <a name="_lpnlk58iv17"></a>Daily Homescreen
Daily messages to parents featured on the homepage of the app

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Message|Text|Free text|No|Required Field|Yes|
|Language|Select|Single Select|Yes| |Yes|
|Daily Home Screen Message Category|Entity Reference [Taxonomy]|Single Select|No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|
|Mandatory Content|Checkbox| | | |Yes|

##### <a name="_x87pqefjwnsh"></a>FAQ
Short responses to frequently asked questions featured in the Chatbot with links related articles

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Question|Text|Free Text|Yes|Required Field|Yes|
|Answer Part 1|Text|Basic HTML Formatting|Yes|Required Field|Yes|
|Answer Part 2|Text|Basic HTML Formatting|Yes| |Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Chatbot SubCategory|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Related Article|Entity Reference [Taxonomy]|Multi Select|Yes| |Yes|
|Child's Age|Entity Reference [Taxonomy]|Multiple Select|No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Mandatory Content|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|

##### <a name="_62h70gka1ana"></a>Games
Play activities/games to stimulate child development, linked with development domains and milestones

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Description|Long Text|Basic HTML Formatting|Yes| |Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Domain|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Type of support|Entity Reference [Taxonomy]|Single Select|No| |No|
|Cover Image|Media Reference|Single|Yes|Required Field|Yes|
|Child Age|Entity Reference [Taxonomy]|Multiple Select|No|Required Field|No|
|Pinned Milestone|Entity Reference [Content]|Multiple Select|No| |No|
|Equipment|Checkbox|Single|No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Mandatory Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|

##### Guide
Modules created for parents containing the most important age-period-specific content (eg. articles, games, health tools).

|**Fields**|**Type**|**Usage**|**Required**|**Translate Field**|
| :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Yes|
|Child Age|Entity Reference [Taxonomy]|Single Select|No|No|
|Positive message to parents for this age period|Long Text|Basic HTML Formatting|No|Yes|
|Related Articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Related Games|Entity Reference [Content]|Multiple Select|No|Yes|
|Licensed Content|Checkbox|Single|No|No|
|Moderation State|Select|Single Select|Yes|Yes|

##### <a name="_qfcdpvub1p21"></a>Health Check-ups – Age Periods
Title and the age period of each health check-up     

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Body|Text|Free text|Yes| |Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|No|
|Age periods for vaccinations and health check-ups|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Pinned Article|Entity Reference [Content]|Single Select|No| |No|
|Pinned Video Article|Entity Reference [Content]|Single Select|No| |No|
|Notification From|Integer|Number|No| |No|
|Notification To|Integer|Number|No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|

##### <a name="_b0c6zjn9ppzx"></a>Linked Pages
Feature that allows running of short surveys with app users

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Description|Long Text|Basic HTML Formatting|Yes| |Yes|
|Type|Select|Single Select|Yes|Required Field|Yes|
|Survey / Feedback Link|URL|URL Link|Yes|Required Field|Yes|
|Licensed Content|Checkbox|Single|No| |No|
|Mandatory Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|

##### <a name="_qrndjw32zd6p"></a>Milestone
Developmental milestones specific to child age periods

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Required Field|Yes|
|Body|Long Text|Basic HTML Formatting|Yes| |Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Child Age|Entity Reference [Taxonomy]|Multiple Select|No|Required Field|No|
|Related Articles|Entity Reference [Content]            	|Multiple Select|No| |No|
|Related Video Articles|Entity Reference [Content]|Multi Select|Yes| |Yes|
|Related Activities|Entity Reference [Content]|Multi Select|No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Mandatory Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |Yes|

##### Pregnancy Weekly Overview
Information about child's size and relevant content for each week of pregnancy.

|**Fields**|**Type**|**Usage**|**Required**|**Translate Field**|
| :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Yes|
|Pregnancy week|Select|Single Select|No|Yes|
|Fruit|Text|Free text|Yes|Yes|
|Fruit Image|Media Reference|Single|Yes|Yes|
|Featured Image 2|Media Reference|Single|No|Yes|
|Average Height|Decimal|Number|No|Yes|
|Average Weight|Decimal|Number|No|Yes|
|Fun Fact|Text|Free text|No|Yes|
|Related Articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Licensed Content|Checkbox|Single|No|No|
|Moderation State|Select|Single Select|Yes|Yes|

##### Quiz
Create quizzes that appear throughout and at the end of courses.

|**Fields**|**Type**|**Usage**|**Required**|**Translate Field**|
| :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Yes|
|Quiz type|Select|Single Select|No|Yes|
|Instructions|Long Text|Plain text|No|Yes|
|Questions|Entity Reference [Content: Quiz Questions]|Inline entity form, multiple|No|Yes|
|Number of Questions|Integer|Number|No|Yes|
|Passing Score|Integer|Number|No|Yes|
|Licensed Content|Checkbox|Single|No|No|
|Moderation State|Select|Single Select|Yes|Yes|

A quiz of type "Single question quiz" may contain only one question — the form blocks saving (and hides the add/duplicate controls) when more than one question is present.

##### Quiz Questions
Individual quiz questions with their answers. Authored only inline from a Quiz's **Questions** field; this type is hidden from the standalone content lists and dropdowns in the admin UI.

|**Fields**|**Type**|**Usage**|**Required**|**Translate Field**|
| :- | :- | :- | :- | :- |
|Title|Text|Free text|Yes|Yes|
|Question|Long Text|Plain text|No|Yes|
|Question type|Select|Single Select|No|No|
|Question image|Media Reference|Single|No|No|
|Answers|Quiz Answer (custom field)|Multiple values|No|Yes|
|Explanation|Long Text|Plain text|No|Yes|

##### <a name="_48d77g9jgi4c"></a>Vaccinations – Age Periods
Name of each vaccine and period in which it is administered

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :- | :- | :- |
|Vaccine Name|Text|Free text|Yes|Required Field|Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Pinned Article|Entity Reference [Content]|Single Select|No| |No|
|Pinned Video Article|Entity Reference [Content]|Single Select|No| |No|
|Age periods for vaccinations and health check-ups|Entity Reference [Taxonomy]|Single Select|No|Required Field|No|
|Related Articles|Entity Reference [Content]|Multiple Select|No| |No|
|Notification From|Integer|Number|No| |No|
|Notification To|Integer|Number|No| |No|
|Vaccination Opens|Integer|Number|No| |No|
|Vaccination Closes|Integer|Number|No| |No|
|Licensed Content|Checkbox|Single|No| |No|
|Pre Populated|Checkbox|Single|No| |No|
|Moderation State|Select|Single Select|Yes| |No|
|From old vaccination calendar|Boolean|Checkbox|Yes| |No|

##### <a name="_ohg04emk3sti"></a>Video Article 
Video articles grouped under 6 thematic categories and videos supporting milestones.  

|**Fields**|**Type**|**Usage**|**Editable**|**Remarks**|**Translate Field**|
| :- | :- | :- | :-: | :- | :- |
|Title|Text|Free text|Yes| |Yes|
|Body|Long Text|Basic HTML Formatting|Yes| |Yes|
|Language|Select|Single Select|Yes|From Drupal core Language module|Yes|
|Category|Entity Reference [Taxonomy]|Single Select|No| |Yes|
|Child Age|Entity Reference [Taxonomy]|Multiple Select|No| |No|
|Child Gender|Entity Reference [Taxonomy]|Single Select|No| |No|
|Parent Gender|Entity Reference [Taxonomy]|Single Select|No| |Yes|
|Keywords|Entity Reference [Taxonomy]|Multiple Select|Yes| |Yes|
|Cover Video|Media Reference|Single|Yes| |Yes|
|Related Articles|Entity Reference [Content]|Multiple Select|No| |Yes|
|Licensed Content|Checkbox|Single|No| |No|
|Premature Content|Checkbox|Single|Yes| |Yes|
|Australian Article|Checkbox|Single|No| |No|
|References and comments|Long Text|Basic HTML Formatting|Yes| |Yes|
|Mandatory Content|Checkbox|Single|No| |No|
|Related Video Articles|Entity Reference [Taxonomy]|Multiple Select|No| |No|
|Seasons|Entity Reference [Taxonomy]|Multiple Select|No| |No|
|Target Audience|Entity Reference [Taxonomy]|Multiple Select|No| |No|
|Generic Content|Checkbox|Single|No| |No|
|Meta keywords|Long Text|Plain text|Yes| |Yes|
|Moderation State|Select|Single Select|Yes| |Yes|