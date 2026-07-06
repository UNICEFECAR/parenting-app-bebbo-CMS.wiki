Web Services allow other applications to read and update information on your site via the Web. REST is one of a number of different ways of making Web Services available on your site. In contrast to other techniques such as SOAP or XML-RPC, REST encourages developers to rely on HTTP methods (such as GET and POST) to operate on resources (data managed by Drupal).
##### <a name="_3g414f2hiomo"></a>Features
The content APIs are built as **Drupal Views REST exports** with custom serializer styles (`bebbo_v1_serializer` for V1, `bebbo_serializer` for V2) that shape each endpoint's JSON envelope and resolve media, taxonomy and translations efficiently.

- Data is available via RESTful API in JSON format (read only)
- APIs are cacheable at the CDN
- **Two API surfaces exist:**
  - **V1 — `/api/*`**: public, read-only; preserves the original mobile-app JSON contract.
  - **V2 — `/v2/api/*`**: same content model plus additional endpoints (course, quiz, guide, weekly-overview), engagement counts and ETag/304 support; can be protected with device attestation + JWT (see below).

##### Authentication (V2)

The `bebbo_api_security` module issues JWTs to genuine app installations via Google Play Integrity, Apple App Attest, or a challenge–response flow for sideloaded builds (`/api/security/*` endpoints). When enforcement is enabled, `/v2/api/*` requests require an `Authorization: Bearer` token. Full details: [`docs/API_SECURITY.md`](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/API_SECURITY.md).

##### <a name="_ddxl8swadt53"></a>APIs

The table below lists the V1 endpoints consumed by the mobile app. Most have a `/v2/api/...` equivalent. The complete, field-level reference for both surfaces — envelopes, query parameters, datatypes and per-endpoint examples — is [`docs/API_REFERENCE.md`](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/API_REFERENCE.md).

|API Name|Sponsor|
| :- | :- |
|Page on Mobile App|Loading screen|
|Purpose|Serves country logo, sponsors logo and national partner image|
|Query Parameters|Not applicable|
|API URL|/api/sponsors/{countryid}: GET|

|API Name|Daily Home Screen Messages|
| :- | :- |
|Page on Mobile App|Home screen|
|Purpose|Serves daily motivational messages based on Language|
|Query Parameters|Not applicable|
|API URL|/api/daily-homescreen-messages/{langcode}: GET|

|API Name|Article|
| :- | :- |
|Page on Mobile App|Advice section|
|Purpose|Serves List of Articles based on Language, Category, Child Age, Child Gender, Parent Gender|
|Query Parameters|childAge, childGender, parentGender, category, pre\_populated, datetime|
|API URL|/api/articles/{langcode}: GET|

|API Name|Video Article|
| :- | :- |
|Page on Mobile App|Advice section|
|Purpose|Serves list of Video Articles based on Language, Category, Child Age, Child Gender, Parent Gender|
|Query Parameters|datetime|
|API URL|/api/video-articles/{langcode}: GET|

|API Name|FAQs|
| :- | :- |
|Page on Mobile App|Chatbot|
|Purpose|Serves categorised list of FAQs based on Language|
|Query Parameters|datetime|
|API URL|/api/faqs/{langcode}: GET|

|API Name|Child Growth (Disabled)|
| :- | :- |
|Page on Mobile App|Child Growth page|
|Purpose|Serves child growth information for development diary based on Language, Child Age, Growth Type, Standard Deviation, Growth Introductory|
|Query Parameters|Not applicable|
|API URL|/api/child-growth-data/{langcode}: GET|

|API Name|Child Development|
| :- | :- |
|Page on Mobile App|Child Development Page|
|Purpose|Serves video articles and list of milestones for each development stage based on Language and Child Age |
|Query Parameters|Not applicable|
|API URL|/api/child-development-data/{langcode}: GET|

|API Name|Milestones|
| :- | :- |
|Page on Mobile App|Child Development Page|
|Purpose|Serves list of Milestones based on the child development with Language and Child Age|
|Query Parameters|pre-populated|
|API URL|/api/milestones/{langcode}: GET|

|API Name|Basic Pages|
| :- | :- |
|Page on Mobile App|links from Terms and Conditions screen and left navigation|
|Purpose|Serves basic detail pages based on the Language|
|Query Parameters|Not applicable|
|API URL|/api/basic-pages/{langcode}: GET|

|API Name|Vaccinations|
| :- | :- |
|Page on Mobile App|Vaccination tool|
|Purpose|Serves vaccination calendar information based on Language and Age Period for vaccination|
|Query Parameters|Not applicable|
|API URL|/api/vaccinations/{langcode}: GET|

|API Name|Health Checkups|
| :- | :- |
|Page on Mobile App|Health Checkup Page|
|Purpose|Serves health checkups details for development diary based on Language and Age Period for health check-up|
|Query Parameters|Not applicable|
|API URL|/api/health-checkup-data/{langcode}: GET|

|API Name|Surveys (also called Linked pages)|
| :- | :- |
|Page on Mobile App|Links from left navigation and Home screen|
|Purpose|Serves survey, feedback or user guide details which includes external links and description based on Language.|
|Query Parameters|Not applicable|
|API URL|/api/surveys/{langcode}: GET|

|API Name|List Taxonomy Vocabularies (Unused)|
| :- | :- |
|Page on Mobile App|Throughout the app|
|Purpose|Serves vocabularies list based on language [Category, Child Age, Child Growth, Child Gender, Parent Gender, Season, Growth Introductory, Growth Type, Standard Deviation,Growth Period|
|Query Parameters|Not applicable|
|API URL|/api/vocabularies/{langcode}: GET|

|API Name|List Taxonomy Terms for Vocabulary|
| :- | :- |
|Page on Mobile App|Throughout the app|
|Purpose|Serves vocabularies term list based on language|
|Query Parameters|Not applicable|
|API URL (unused)|/api/taxonomies/{langcode}/{vocabulary}: GET|
|API URL (used)|/api/taxonomies/{langcode}/all: GET|


|API Name|Child Development Pinned Articles (unused)|
| :- | :- |
|Page on Mobile App|Development tool|
|Purpose|Serves List of Articles pinned to Child Development based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/child_development/{ageID}: GET (or)|

|API Name|Child Growth Pinned Articles|
| :- | :- |
|Page on Mobile App|Child Growth tool|
|Purpose|Serves List of Articles pinned to Child Growth based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/child_growth: GET|

|API Name|Vaccination Pinned Articles|
| :- | :- |
|Page on Mobile App|Vaccination tool|
|Purpose|Serves List of Articles pinned to each Vaccination based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/vaccinations: GET|

|API Name|Health Checkups Pinned Articles|
| :- | :- |
|Page on Mobile App|Health Check-up tool|
|Purpose|Serves List of Articles pinned to each Health Checkup based on Language|
|Query Parameters|Not applicable|
|API URL|/api/pinned-contents/{langcode}/health_check_ups:|

|API Name|Activities|
| :- | :- |
|Page on Mobile App|Game section|
|Purpose|Serves Activity related information based on activity category, country, child age and language|
|Query Parameters|pre-populated|
|API URL|/api/activities/{langcode}: GET|

|API Name|Milestone Related Articles|
| :- | :- |
|Page on Mobile App|Development tool|
|Purpose|Serves List of Articles related to each milestone based on Language|
|Query Parameters|Not applicable|
|API URL|/api/related-article-contents/{langcode}/{type}: GET|

|API Name|Force Update Check|
| :- | :- |
|Page on Mobile App|Splash screen|
|Purpose|Will provide information about whether the mobile has to forcefully update data.|
|Query Parameters|Not applicable|
|API URL|/api/check-update/{countryid}: GET|

|API Name|FAQs Pinned Articles|
| :- | :- |
|Page on Mobile App|Chatbot|
|Purpose|Serves updated related article content based on datetime|
|Query Parameters|datetime|
|API URL|/api/pinned-contents/{langcode}/faq: GET|

|API Name|Deleted Content|
| :- | :- |
|Purpose|Serves list of content changed from published to any other state content (article, faq, games, video article)|
|Query Parameters|datetime|
|API URL|/api/archive/{langcode}: GET|

|API Name|Standard Deviation|
| :- | :- |
|Purpose|Serves child growth content for different height and weight scenarios based on Child Age|
|Query Parameters|Not applicable|
|API URL|/api/standard_deviation/{langcode}: GET|

##### V2-only endpoints

In addition to the V2 equivalents of the endpoints above, the V2 surface serves:

|API URL|Purpose|
| :- | :- |
|/v2/api/course/{langcode}: GET|Course content with engagement counts|
|/v2/api/quiz/{langcode}: GET|Quiz content|
|/v2/api/guide/{langcode}: GET|Guide content|
|/v2/api/weekly-overview/{langcode}: GET|Weekly overview content|
