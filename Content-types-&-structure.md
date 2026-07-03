This section details the different content types used in the CMS and their structures. Field tables are generated from the site configuration (`config/sync/`) — the **Machine name** column matches the field name in configuration and in the REST API transforms.

List of content types

1. Article (`article`)
2. Basic pages (`page`)
3. Child Development – Age Periods (`child_development`)
4. Child Growth – Age Periods (`child_growth`)
5. Course (`course`)
6. Courses Module (`courses_module`)
7. Daily Homescreen (`daily_homescreen_messages`)
8. FAQ (`faq`)
9. Games (`activities`)
10. Guide (`guide`)
11. Health Check-ups – Age Periods (`health_check_ups`)
12. Linked Pages (`survey`)
13. Milestone (`milestone`)
14. Pregnancy Weekly Overview (`pregnancy_weekly_overview`)
15. Quiz (`quiz`)
16. Quiz Questions (`quiz_questions`)
17. Vaccinations – Age Periods (`vaccinations`)
18. Video Article (`video_article`)

##### Article (`article`)
Articles grouped in thematic categories providing information and advice for parents.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Body|body|Long Text (HTML)|Formatted text|No|Yes|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Analytics Updated|field_analytics_updated|Timestamp|Number|No|No|
|Australian Article|field_australian_article|Checkbox|Single checkbox|No|No|
|Body Rendered|field_body_rendered|Long Text (HTML)|Formatted text|No|Yes|
|Child Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|No|
|Child Gender|field_child_gender|Entity Reference [Taxonomy]|Single Select (child_gender)|Yes|No|
|Category|field_content_category|Entity Reference [Taxonomy]|Single Select (category)|Yes|No|
|Cover Image|field_cover_image|Media Reference|Single (image)|Yes|Yes|
|Do not feature|field_do_not_feature|Checkbox|Single checkbox|No|No|
|Embedded Images|field_embedded_images|Text|Free text, multiple values|No|Yes|
|Generic Content|field_generic_content|Checkbox|Single checkbox|No|No|
|Keywords|field_keywords|Entity Reference [Taxonomy]|Multiple Select (keywords)|No|Yes|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Like Count|field_like_count|Integer|Number|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|No|
|Meta keywords|field_meta_keywords|Long Text (plain)|Plain text|No|Yes|
|Parent Gender|field_parent_gender|Entity Reference [Taxonomy]|Single Select (parent_gender)|Yes|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Premature Content|field_premature_content|Checkbox|Single checkbox|No|Yes|
|Read Count|field_read_count|Integer|Number|No|No|
|References and comments|field_references_and_comments|Long Text (HTML)|Formatted text|No|Yes|
|Related Articles|field_related_articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Related Video Articles|field_related_video_articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Subcategory|field_subcategory|Entity Reference [Taxonomy]|Single Select (subcategory)|No|No|
|Target Audience|field_target_audience|Entity Reference [Taxonomy]|Multiple Select (target_audience)|No|No|
|Type of Article|field_type_of_article|Entity Reference [Taxonomy]|Single Select (type_of_article)|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Basic pages (`page`)
Pages containing information like Terms and Conditions, About Us & Privacy Policy.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Body|body|Long Text (HTML)|Formatted text|No|Yes|
|Body Rendered|field_body_rendered|Long Text (HTML)|Formatted text|No|Yes|
|Embedded Images|field_embedded_images|Text|Free text, multiple values|No|Yes|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|No|
|Meta tags|field_meta_tags|Meta tags|System-managed|No|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Layout|layout_builder__layout|Layout (Layout Builder)|System-managed|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Child Development – Age Periods (`child_development`)
Features key development article for each age period.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Short description|body|Long Text (HTML)|Formatted text|No|No|
|Child Age|field_activity_child_age|Entity Reference [Taxonomy]|Single Select (child_age)|Yes|No|
|Child Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|No|
|Home Message After End|field_home_message_after_end|Decimal|Number|No|No|
|Home Message After Start|field_home_message_after_start|Decimal|Number|No|No|
|Home Message Before End|field_home_message_before_end|Decimal|Number|No|No|
|Home Message Before Start|field_home_message_before_start|Decimal|Number|No|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|No|
|Milestone Instructions|field_milestone_instructions|Long Text (HTML)|Formatted text|No|Yes|
|Pinned Video Article for Boy Baby|field_pinned_article_for_boy|Entity Reference [Content]|Single Select|Yes|No|
|Pinned Video Article for Girl Baby|field_pinned_article_for_girl|Entity Reference [Content]|Single Select|Yes|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Child Growth – Age Periods (`child_growth`)
Growth scenario corresponding to measures of weight and height/length in relation to WHO Growth charts.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Description|body|Long Text (HTML)|Formatted text|No|Yes|
|Child Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|No|
|Growth Type|field_growth_type|Entity Reference [Taxonomy]|Single Select (growth_type)|Yes|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Pinned Articles|field_related_articles|Entity Reference [Content]|Multiple Select|Yes|No|
|Pinned Video Articles|field_related_video_articles|Entity Reference [Content]|Multiple Select|No|No|
|Standard Deviation|field_standard_deviation|Entity Reference [Taxonomy]|Single Select (standard_deviation_category)|Yes|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Course (`course`)
Learning courses for service providers, parents and caregivers created by grouping course modules.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Analytics Updated|field_analytics_updated|Timestamp|Number|No|No|
|Certificate|field_certificate|Media Reference|Single (image)|No|Yes|
|Child Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|Yes|
|References and Comments|field_commentsand_references|Long Text (HTML)|Formatted text|No|Yes|
|Course Category|field_course_category|Entity Reference [Taxonomy]|Single Select (course_category)|No|Yes|
|Course Duration|field_course_duration|Integer|Number|No|Yes|
|Course Expiry|field_course_expiry|Date|Date picker|No|Yes|
|Course Link|field_course_link|Text|Free text|No|Yes|
|Modules|field_course_modules|Entity Reference [Content]|Multiple Select (courses_module)|No|Yes|
|Cover Image|field_cover_image|Media Reference|Single (image)|Yes|Yes|
|Description|field_description|Long Text (HTML)|Formatted text|No|Yes|
|Feedback question|field_feedback_question|Text|Free text, multiple values|No|Yes|
|Feedback required|field_feedback_required|Checkbox|Single checkbox|No|Yes|
|Final assessment|field_final_assessment|Entity Reference [Content]|Single Select|No|Yes|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Like Count|field_like_count|Integer|Number|No|No|
|Module numbering style|field_module_numbering_style|Select|Single Select (Numbers (1., 2., 3. Etc.), Letters (A., B., C.))|No|Yes|
|Modules unlock after completing previous|field_modules_unlock|Checkbox|Single checkbox|No|Yes|
|Number of modules|field_number_of_modules|Integer|Number|No|Yes|
|Read Count|field_read_count|Integer|Number|No|No|
|Target Audience|field_target_audience|Entity Reference [Taxonomy]|Multiple Select (target_audience)|No|Yes|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Courses Module (`courses_module`)
Modules created by grouping content (eg. articles, games, video articles) together.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Course Content|field_course_content|Entity Reference [Content]|Multiple Select|No|Yes|
|Module Title|field_module_title|Text|Free text|No|Yes|
|Numbering style|field_numbering_style|Select|Single Select (Numbers (1., 2., 3. Etc.), Letters (A., B., C.))|No|No|
|Optional module|field_optional_module|Checkbox|Single checkbox|No|Yes|
|Resource File (External)|field_resource_file_external|Link|URL Link|No|Yes|
|Resource File (Internal)|field_resource_file_internal|Media Reference|Single (document)|No|Yes|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Daily Homescreen (`daily_homescreen_messages`)
Daily messages to parents featured on the homepage of the app.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Body|body|Long Text (HTML)|Formatted text|No|Yes|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Daily Home Screen Message Category|field_daily_message_category|Entity Reference [Taxonomy]|Single Select (daily_home_screen_message_catego)|No|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|Yes|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### FAQ (`faq`)
Short responses to frequently asked questions featured in the Chatbot with links to related articles.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Answer Part 1|body|Long Text (HTML)|Formatted text|Yes|Yes|
|Answer Part 2|field_answer_part_2|Long Text (HTML)|Formatted text|No|Yes|
|Chatbot SubCategory|field_chatbot_subcategory|Entity Reference [Taxonomy]|Single Select (chatbot_subcategory)|Yes|No|
|Child's Age|field_child_s_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|No|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|No|
|Related Article|field_pinned_article|Entity Reference [Content]|Single Select|No|Yes|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Games (`activities`)
Play activities/games to stimulate child development, linked with development domains and milestones.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Description|body|Long Text (HTML)|Formatted text|No|Yes|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Domain|field_activity_category|Entity Reference [Taxonomy]|Single Select (activity_category)|Yes|No|
|Analytics Updated|field_analytics_updated|Timestamp|Number|No|No|
|Body Rendered|field_body_rendered|Long Text (HTML)|Formatted text|No|Yes|
|Child Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|No|
|Cover Image|field_cover_image|Media Reference|Single (image)|Yes|Yes|
|Embedded Images|field_embedded_images|Text|Free text, multiple values|No|Yes|
|Equipment|field_equipment|Checkbox|Single checkbox|No|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Like Count|field_like_count|Integer|Number|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Read Count|field_read_count|Integer|Number|No|No|
|Pinned Milestone|field_related_articles|Entity Reference [Content]|Multiple Select|No|No|
|Type of support|field_type_of_support|Entity Reference [Taxonomy]|Single Select (type_of_support)|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Guide (`guide`)
Modules created for parents containing the most important age-period-specific content (eg. articles, games, health tools).

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Child Age|field_child_age_guide|Entity Reference [Taxonomy]|Single Select (child_age)|No|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Positive message to parents for this age period|field_message|Long Text (HTML)|Formatted text|No|Yes|
|Related Articles|field_related_articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Related Games|field_related_games|Entity Reference [Content]|Multiple Select|No|Yes|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Health Check-ups – Age Periods (`health_check_ups`)
Title and the age period of each health check-up.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Body|body|Long Text (HTML)|Formatted text|No|Yes|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Age periods for vaccinations and health check-ups|field_growth_period|Entity Reference [Taxonomy]|Single Select (growth_period)|Yes|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Notification From|field_notification_from|Integer|Number|No|No|
|Notification To|field_notification_to|Integer|Number|No|No|
|Pinned Article|field_pinned_article|Entity Reference [Content]|Single Select|No|No|
|Pinned Video Article|field_pinned_video_article|Entity Reference [Content]|Single Select|No|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Linked Pages (`survey`)
Feature that allows running of short surveys with app users.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Description|body|Long Text (HTML)|Formatted text|No|Yes|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|Yes|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Link|field_survey_link|Link|URL Link|Yes|Yes|
|Type|field_type|Select|Single Select (Survey, Special survey, Feedback, User Guide, Donate)|Yes|Yes|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Milestone (`milestone`)
Developmental milestones specific to child age periods.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Body|body|Long Text (HTML)|Formatted text|No|Yes|
|Child Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|Yes|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|Yes|
|Related Activities|field_related_activities|Entity Reference [Content]|Single Select|No|No|
|Related Articles|field_related_articles|Entity Reference [Content]|Multiple Select|No|No|
|Related Video Articles|field_related_video_articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Pregnancy Weekly Overview (`pregnancy_weekly_overview`)
Information about child's size and relevant content for each week of pregnancy.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Average Height|field_average_height|Decimal|Number|No|Yes|
|Average Weight|field_average_weight|Decimal|Number|No|Yes|
|Fruit Image|field_featured_image_1|Media Reference|Single (image)|Yes|Yes|
|Featured Image 2|field_featured_image_2|Media Reference|Single (image)|No|Yes|
|Fruit|field_fruit|Text|Free text|Yes|Yes|
|Fun Fact|field_fun_fact|Text|Free text|No|Yes|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Pregnancy week|field_parental_week|Select|Single Select (1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41)|No|Yes|
|Related Articles|field_related_articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Quiz (`quiz`)
Create quizzes that appear throughout and at the end of courses.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Instructions|field_instructions|Long Text (plain)|Plain text|No|Yes|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Number of Questions|field_number_of_questions|Integer|Number|No|Yes|
|Passing Score|field_passing_score|Integer|Number|No|Yes|
|Questions|field_quiz_questions|Entity Reference [Content]|Multiple Select (quiz_questions)|No|Yes|
|Quiz type|field_quiz_type|Select|Single Select (Show correct answer after each question, Show correct answers at the end of quiz, Single question quiz)|No|Yes|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

A quiz of type "Single question quiz" may contain only one question — the form blocks saving (and hides the add/duplicate controls) when more than one question is present.


##### Quiz Questions (`quiz_questions`)
Individual quiz questions with their answers. Authored only inline from a Quiz's Questions field; this type is hidden from the standalone content lists and dropdowns in the admin UI.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Answers|field_answers|Quiz Answer (custom)|System-managed|No|Yes|
|Explanation|field_explanation|Long Text (plain)|Plain text|No|Yes|
|Question|field_question|Long Text (plain)|Plain text|No|Yes|
|Question image|field_question_image|Media Reference|Single (image)|No|No|
|Question type|field_question_type|Select|Single Select (True or False, Multiple Choice)|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Vaccinations – Age Periods (`vaccinations`)
Name of each vaccine and period in which it is administered.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Body|body|Long Text (HTML)|Formatted text|No|Yes|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Age periods for vaccinations and health check-ups|field_growth_period|Entity Reference [Taxonomy]|Single Select (growth_period)|Yes|No|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Notification From|field_notification_from|Integer|Number|No|No|
|Notification To|field_notification_to|Integer|Number|No|No|
|Old Calendar|field_old_calendar|Checkbox|Single checkbox|No|Yes|
|Pinned Article|field_pinned_article|Entity Reference [Content]|Single Select|No|No|
|Pinned Video Article|field_pinned_video_article|Entity Reference [Content]|Single Select|No|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Related Articles|field_related_articles_vacci|Entity Reference [Content]|Multiple Select|No|No|
|Vaccination Closes|field_vaccination_closes|Integer|Number|No|No|
|Vaccination Opens|field_vaccination_opens|Integer|Number|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

##### Video Article (`video_article`)
Video articles grouped under thematic categories and videos supporting milestones.

|**Field**|**Machine name**|**Type**|**Usage**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- | :- |
|Title|title|Text|Free text|Yes|Yes|
|Language|langcode|Select|Single Select|Yes|—|
|Body|body|Long Text (HTML)|Formatted text|No|Yes|
|Feeds item|feeds_item|Feeds item (system)|System-managed|No|Yes|
|Analytics Updated|field_analytics_updated|Timestamp|Number|No|No|
|Australian Article|field_australian_article|Checkbox|Single checkbox|No|No|
|Body Rendered|field_body_rendered|Long Text (HTML)|Formatted text|No|Yes|
|Child Age|field_child_age|Entity Reference [Taxonomy]|Multiple Select (child_age)|Yes|No|
|Child Gender|field_child_gender|Entity Reference [Taxonomy]|Single Select (child_gender)|Yes|No|
|Category|field_content_category|Entity Reference [Taxonomy]|Single Select (category)|Yes|No|
|Cover Video|field_cover_video|Media Reference|Single (remote_video, video)|Yes|Yes|
|Embedded Images|field_embedded_images|Text|Free text, multiple values|No|Yes|
|Generic Content|field_generic_content|Checkbox|Single checkbox|No|No|
|Keywords|field_keywords|Entity Reference [Taxonomy]|Multiple Select (keywords)|No|Yes|
|Licensed Content|field_licensed_content|Checkbox|Single checkbox|No|No|
|Like Count|field_like_count|Integer|Number|No|No|
|Mandatory Content|field_mandatory_content|Checkbox|Single checkbox|No|No|
|Meta keywords|field_meta_keywords|Long Text (plain)|Plain text|No|Yes|
|Parent Gender|field_parent_gender|Entity Reference [Taxonomy]|Single Select (parent_gender)|Yes|No|
|Pre Populated|field_pre_populated|Checkbox|Single checkbox|No|No|
|Premature Content|field_premature_content|Checkbox|Single checkbox|No|Yes|
|Read Count|field_read_count|Integer|Number|No|No|
|References and comments|field_references_and_comments|Long Text (HTML)|Formatted text|No|Yes|
|Related Articles|field_related_articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Related Video Articles|field_related_video_articles|Entity Reference [Content]|Multiple Select|No|Yes|
|Seasons|field_seasons|Entity Reference [Taxonomy]|Single Select|No|No|
|Target Audience|field_target_audience|Entity Reference [Taxonomy]|Multiple Select (target_audience)|No|No|
|Moderation State|moderation_state|Select|Single Select|Yes|Yes|

## Media types

Reusable media referenced by the content types above (Cover Image, Cover Video, Certificate, resource files, question images).

##### Document (`document`)
Use this media type to upload and manage documents and audio files.

|**Field**|**Machine name**|**Type**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- |
|Name|name|Text|Yes|Yes|
|File|field_media_file|File|No|Yes|

##### Image (`image`)
Use local images for reusable media.

|**Field**|**Machine name**|**Type**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- |
|Name|name|Text|Yes|Yes|
|Feeds item|feeds_item|feeds_item|No|Yes|
|Image|field_media_image|Image|Yes|Yes|

##### Remote video (`remote_video`)
A remotely hosted video from YouTube or Vimeo.

|**Field**|**Machine name**|**Type**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- |
|Name|name|Text|Yes|Yes|
|Feeds item|feeds_item|feeds_item|No|Yes|
|Video URL|field_media_oembed_video|Text|Yes|Yes|
|Video Embed URL|field_video_embed_url|Video URL|Yes|Yes|

##### Video (`video`)
A locally hosted video file.

|**Field**|**Machine name**|**Type**|**Required**|**Translatable**|
| :- | :- | :- | :- | :- |
|Name|name|Text|Yes|Yes|
|Video file|field_media_video_file|File|Yes|Yes|
