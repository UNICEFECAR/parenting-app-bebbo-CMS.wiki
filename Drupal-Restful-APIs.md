Web Services allow other applications to read and update information on your site via the Web. REST is one of a number of different ways of making Web Services available on your site. In contrast to other techniques such as SOAP or XML-RPC, REST encourages developers to rely on HTTP methods (such as GET and POST) to operate on resources (data managed by Drupal).
##### <a name="_3g414f2hiomo"></a>Features
Drupal Serialization module to provide a customizable, extensible RESTful API of data managed by Drupal. It allows you to interact with any content entity (nodes, users, comments etc.) or Drupal config entity (vocabularies, user roles etc.) and watchdog database log entries.

- modules can expose additional resources
- supports GET/POST/PATCH/DELETE
- integrates with Drupal's role-based authentication system automatically: one permission per resource (and per verb)
- modules can add authentication mechanisms, these can then be applied to any of the resources
- modules can add more serialization formats — see the Serialization module.
##### <a name="_ddxl8swadt53"></a>APIs
Following are the key considerations while building the APIs.

1. Data will be available via RESTful API in JSON format (read only)
1. API provides read-only data access.
1. APIs are cached in the CDN
1. API Urls were constructed leveraging default views/rest API and Serialisation module.

|API Name|Sponsor API|
| :- | :- |
|Page on Mobile App|Daily Messages Listing Page|
|Purpose|Serves country logo, sponsors logo and national partner image|
|Query Parameters|Not applicable|
|API URL|/api/sponsors/{countryid}: GET|

|API Name|Daily Home Screen Messages API|
| :- | :- |
|Page on Mobile App|Daily Messages Listing Page|
|Purpose|Serves daily messages based on Language|
|Query Parameters|Not applicable|
|API URL|/api/daily-homescreen-messages/{langcode}: GET|

|API Name|Article API|
| :- | :- |
|Page on Mobile App|Article Listing Page|
|Purpose|Serves List of Articles based on Language, Category, Child Age, Child Gender, Parent Gender|
|Query Parameters|childAge, childGender, parentGender, category, pre\_populated, datetime|
|API URL|/api/articles/{langcode}: GET|

|API Name|Video Article API|
| :- | :- |
|Page on Mobile App|Video Article Listing Page|
|Purpose|Serves List of Video Articles based on Language, Category, Child Age, Child Gender, Parent Gender|
|Query Parameters|datetime|
|API URL|/api/video-articles/{langcode}: GET|

|API Name|FAQs API|
| :- | :- |
|Page on Mobile App|FAQ Listing Page|
|Purpose|Serves Categorised List of FAQs based on Language, chatbot sub category|
|Query Parameters|datetime|
|API URL|/api/faqs{langcode}: GET|

|API Name|Child Growth API (Disabled)|
| :- | :- |
|Page on Mobile App|Child Growth page|
|Purpose|Serves child growth information for development diary based on Language, Child Age, Growth Type, Standard Deviation, Growth Introductory|
|Query Parameters|Not applicable|
|API URL|/api/child-growth-data/{langcode}: GET|

|API Name|Child Development API|
| :- | :- |
|Page on Mobile App|Child Development Page|
|Purpose|Serves child development information for development diary based on Language, Child Age and list of milestones for each development stage.|
|Query Parameters|Not applicable|
|API URL|/api/child-development-data/{langcode}: GET|

|API Name|Milestones API|
| :- | :- |
|Page on Mobile App|Child Development Page|
|Purpose|Serves list of Milestones based on the child development with Language, Child Age|
|Query Parameters|pre-populated|
|API URL|/api/milestones/{langcode}: GET|

|API Name|Basic Pages API|
| :- | :- |
|Page on Mobile App|Basic Page|
|Purpose|Serves basic detail pages based on the Language|
|Query Parameters|Not applicable|
|API URL|/api/basic-pages/{langcode}: GET|

|API Name|Vaccinations API|
| :- | :- |
|Page on Mobile App|Vaccination Page|
|Purpose|Serves vaccination calendar information for development diary based on Language, Growth Period|
|Query Parameters|Not applicable|
|API URL|/api/vaccination-data/{langcode}: GET|

|API Name|Health Checkups API|
| :- | :- |
|Page on Mobile App|Health Checkup Page|
|Purpose|Serves health checkups details for development diary based on Language, Growth Period|
|Query Parameters|Not applicable|
|API URL|/api/health-checkup-data/{langcode}: GET|

|API Name|Survey/Feedback/User Guide|
| :- | :- |
|Page on Mobile App|Survey and Feedback Page|
|Purpose|Serves survey or feedback or user guide details which includes third party survey link, language.|
|Query Parameters|Not applicable|
|API URL|/api/surveys/{langcode}: GET|

|API Name|List Taxonomy Vocabularies|
| :- | :- |
|Page on Mobile App|Daily Messages Listing Page|
|Purpose|Serves vocabularies list based on language [Category, Child Age, Child Growth, Child Gender, Parent Gender, Season, Growth Introductory, Growth Type, Standard Deviation,Growth Period|
|Query Parameters|Not applicable|
|API URL|/api/vocabularies/{langcode}: GET|

|API Name|List Taxonomy Terms for Vocabulary|
| :- | :- |
|Page on Mobile App|Daily Messages Listing Page|
|Purpose|Serves vocabularies term list based on language|
|Query Parameters|Not applicable|
|API URL|/api/taxonomies/{langcode}/{vocabulary}: GET|

|API Name|Child Development Pinned Articles|
| :- | :- |
|Page on Mobile App|Pinned Articles API|
|Purpose|Serves List of Articles pinned to each content of the content type Child Development based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/{type}: GET (or)|

|API Name|Child Growth Pinned Articles|
| :- | :- |
|Page on Mobile App|Pinned Articles API|
|Purpose|Serves List of Articles pinned to each content of the content type Child Growth based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/{type}: GET|

|API Name|Vaccination Pinned Articles|
| :- | :- |
|Page on Mobile App|Pinned Articles API|
|Purpose|Serves List of Articles pinned to each content of the content type Vaccination based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/{type}: GET|

|API Name|Health Checkups Pinned Articles|
| :- | :- |
|Page on Mobile App|Pinned Articles API|
|Purpose|Serves List of Articles pinned to each content of the content type Health Checkups based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/{type}:|

|API Name|Activities API|
| :- | :- |
|Page on Mobile App|Activities Page|
|Purpose|Serves Activity related information based on activity category, country, child age and language|
|Query Parameters|pre-populated|
|API URL|/api/activities/{langcode}: GET|

|API Name|List Taxonomy Vocabularies|
| :- | :- |
|Page on Mobile App|Daily Messages Listing Page|
|Purpose|Serves vocabularies list based on language [Category, Child Age, Child Growth, Child Gender, Parent Gender, Season, Growth Introductory, Growth Type, Standard Deviation,Growth Period|
|Query Parameters|Not applicable|
|API URL|/api/vocabularies/{langcode}: GET|

|API Name|List Taxonomy Terms for Vocabulary|
| :- | :- |
|Page on Mobile App|Daily Messages Listing Page|
|Purpose|Serves vocabularies term list based on language|
|Query Parameters|Not applicable|
|API URL|/api/taxonomies/{langcode}/{vocabulary}: GET|

|API Name|Milestone Related Articles|
| :- | :- |
|Page on Mobile App|Related Article API|
|Purpose|Serves List of Articles related to each content of the content type milestone based on Language|
|Query Parameters|Not applicable|
|API URL|/api/related-article-contents/{langcode}/{type}: GET|

|API Name|Forcefull Update Check API|
| :- | :- |
|Page on Mobile App|Daily Messages Listing Page|
|Purpose|Will provide information about whether the mobile has to forcefully update data.|
|Query Parameters|Not applicable|
|API URL|/api/check-update/{countryid}: GET|

|API Name|FAQs Updated API|
| :- | :- |
|Page on Mobile App|FAQ Listing Page|
|Purpose|Serves updated related article content based on datetime|
|Query Parameters|datetime|
|API URL|/api/pinned-contents/{langcode}/faq: GET|

|API Name|Deleted Content API|
| :- | :- |
|Purpose|Serves list of content changed from published to any other state content (article, faq, games, video article)|
|Query Parameters|datetime|
|API URL|/api/archive/{langcode}: GET|

|API Name|Standard Deviation JSON API|
| :- | :- |
|Purpose|Serves child growth content based on good text, warning small height text, etc|
|Query Parameters|Not applicable|
|API URL|/api/archive/{langcode}: GET|