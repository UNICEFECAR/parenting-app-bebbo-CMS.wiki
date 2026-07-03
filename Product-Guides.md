#### <a name="_crjp0cg21vdl"></a>Content Workflow

The Workflows describe how a piece of content moves from creation to the publishing of the content.

● The CMS provides the country users a Content Workflow that ensures that content is reviewed by specific roles in the system, through a specific process before it is published.

● The key country users who participate in the workflow are: Editors, SMEs, Senior Editors and Translators

● Each of the roles have specific permissions & activities in the workflow

-  Editor - creates content

- SME - Subject Matter Expert reviews the content

- Senior Editor - has the final authority and can publish content.

● The document goes through different states during the workflow process

- Below is a list of states in the workflow and what it indicates:

|State|Description|
| :- | :- |
|Draft|Indicates that content is not fully ready and work is in progress|
|SME Review|Indicates that the content is ready and submitted for SME review|
|Sr. Editor Review|Indicates that the content is ready and submitted for Sr. Editor review|
|Require Modification|Indicates that content has been submitted for review and SME has requested for the content to be modified|
|Published|Indicates that content is published and can be viewed|
|Archive|Indicates that content is not available to be viewed (unpublished)|
|Review After Translation|Indicates that the content has been reviewed after being translated through Memsource.|

##### <a name="_8durzif86t0c"></a>Roles & Responsibilities
**Editor Content:**

Editors are able to create content. The article remains in Draft mode while they make changes to it. When a piece of material is in draft form, work is still being done and it is not yet finished.

When the content for the Editor is complete, the user can send it to the Senior Editor or SME for review.

In your capacity as Editor, you can: Create new Content and Assign for Review to SME or Senior Editor Editor can also pick up Content marked as 'Require Modification' in the Country Content page User can make edits to the Content by moving it to the 'Draft' mode Once the Editor's Content is prepared, it can again be sent for Review to SME or Senior Editor SME (Subject Matter Expert) reviews Content.

**SME’s main role is to review content:**

- User picks up content marked as ‘SME Review’ in the Country Content page

- Once User reviews he repost that content back to an Editor for further corrections or Senior Editor for final review

- Content that needs further corrections is marked as ‘Require Modification’

- Content that is ready to be  published  marked as ‘Sr. Editor Review’

- SME can set ‘SME Review’ state, which indicates that content is not fully ready and work is in progress.

- As SME: Review content posted by the Editors and Submit to the Senior Editor

- Senior Editor  has the final authority and can publish content. 

**Senior Editor’s roles & responsibilities:** 

- User picks up content marked as ‘Sr. Editor Review’ in the Country Content page

- Once User reviews re-posts that content back to an Editor for further corrections or User can ‘Publish’ the same.

- Content that needs further corrections is marked as ‘Require Modification’

- Content that is ready to be published   marked as ‘Published’

- As Senior Editor:  Review content submitted by the Editor or SME and then either Publish the same or send it back for correction

- Senior editor can also move ‘Published’ content to ‘Archived’ state. This is normally done if a content is no longer required /old/ outdated.
##### <a name="_9qe1dbiswvgm"></a>Roles & Permissions


|**ROLES**|**PERMISSIONS**|
| :- | :- |
|Editor|<p>1\.       Login in to Bebbo system</p><p>2\.       View content belonging to all Countries in the Global Content tab</p><p>3\.       View content belonging to your Country in the Country Content tab</p><p>4\.       Proofread the translation that is received from Memsource</p><p>5\.       Assign Content to your Country</p><p>6\.   	Create new Content and Assign for Review or Draft status to SME or Senior Editor or Edit existing content</p><p> </p>|
|Country Admin|<p>1\.       Login in to Bebbo system</p><p>2\.       View content belonging to all Countries in the Global Content tab</p><p>3\.       View content belonging to your Country in the Country Content tab</p><p>4\.       Assign Content to your Country</p><p>5\.       Manage the users in your Country - Creating new users, editing an existing user and blocking an existing user are some of the activities you can do to Manage users.</p><p>6\.       When change state to Archive need to update revision log message as it is mandatory</p>|
|Senior Editor|<p>1\.       Login in to Bebbo system</p><p>2\.       View content belonging to all Countries in the Global Content tab</p><p>3\.       View content belonging to your Country in the Country Content tab</p><p>4\.       Proofread the translation that is received from Memsource</p><p>5\.       Assign Content to your Country</p><p>6\.       Create new Content and Assign for Review to SME or Publish the same or Edit existing content [same as what the Editor can do]</p><p>7\.       Review content submitted by the Editors or SME and then either Publish the same or send it back for correction.</p><p>8\.       As Senior Editor: Can change the state from Published content to Archive</p><p>9\.       When change state to Archive need to update revision log message as it is mandatory</p>|
|SME (Subject Matter Expert)|<p>1\.       Login in to Bebbo system</p><p>2\.       View content belonging to all Countries in the Global Content tab</p><p>3\.       View content belonging to your Country in the Country Content tab</p><p>4\.       Proofread the translation that is received from Memsource</p><p>5\.       Assign Content to your Country</p><p>6\.       Review content posted by the Editors and Submit to the Senior Editor</p><p>7\.       When change state to Archive need to update revision log message as it is mandatory                  	</p>|
|Translator|<p>1\.       Login in to Bebbo system</p><p>2\.       Accept translation jobs assigned through the Translation Management (TMGMT) local workflow</p><p>3\.       Translate content of every content type (articles, video articles, courses, course modules, guides, quizzes, pregnancy weekly overviews, etc.)</p><p>4\.       Translate taxonomy terms (all vocabularies except Age periods for vaccinations and health check-ups, and Type of Article)</p><p>5\.       Translate document media and interface strings</p><p>6\.       Create media items needed while translating</p>|
|Global Admin|<p>Global admin users can perform all the activities of country level users.</p><p>Beside the above the Global admin can also</p><p>1\.       How to navigate the Bebbo CMS</p><p>2\.       Dashboard</p><p>3\.       Onboard a Country</p><p>4\.       Offload a Country</p><p>5\.       View and Export Reports  </p><p>6\.       Manage Force Update</p><p>7\.       Configure Google Analytics Settings</p><p>8\.       Exclusive Content Features for Global Admin</p><p>a.       Manage Translations with Memsource</p><p>b.       Manage Taxonomies</p><p>c.       Create additional content types</p><p>d.       Country listing : all content</p><p>e.       Additional field level permissions </p><p>9\.       Create a ‘Global Country’ for managing Master Language</p>|

##### Content Translation

Content is translated through the **Translation Management (TMGMT)** module using one of the following providers, configured per environment:

- **Machine translation providers**: DeepL, Google Translate, Microsoft Translator
- **Memsource (Phrase) Cloud** — professional translation workflow
- **AI Translate** — translation via the OpenAI provider directly from a content item's **Translate** tab, preserving HTML markup and translating image alt/title attributes (requires the OpenAI API key to be configured; see the repository README's Feature Setup section)
- **Local translators** — users with the Translator role accept and complete translation jobs inside the CMS

##### Bulk content import

Editors with the appropriate permissions can bulk-import content, media, users and taxonomy terms from CSV files using the **Feeds** module. An import type exists for each target (articles, analytics data, homescreen messages, media, users, and one per vocabulary).

##### Content syndication between environments

The **Entity Share** module syndicates content between environments and sites: a site can pull published content (nodes, media, taxonomy terms) from the production or staging environment over authenticated channels. Channel definitions are shared configuration; credentials are set per environment.

##### <a name="_qktrfxgxlwmk"></a>Country Workflow 
Country and Language definition

1. Countries will have languages associated with them
   1. E.g. Greece country will get associated with Greece-Greek
1. Countries can have multiple languages.
   1. E.g. Tajikistan has Tajikistan-Russian and Tajikistan-Tajik
1. No Language can have more than one country
   1. E.g. Greece-Greek will not be associated with any other country other than Greece.
   1. Languages will be associated with the users and not the country.
   1. Master language will also be associated with the respective users.
4. A content in a specific language will be associated with one country.
   E.g.: An article content named “abc” in “Albania - Albanian” language can be associated with only the Albania country.
   North Macedonia country can assign the article “abc” to “North Macedonia- Albanian”
   This means that any language will be shared between countries. (Refer point no. 3)
   This Article “abc” will have the same Node ID for both languages North Macedonia- Albanian and Albania - Albanian.
5. All translations need a Source Language
5. List of Languages: [Green are Master languages as shown below]
5. Users will be associated with master languages and their respective languages.
   E.g.: For Albania country editorial users, both Albania (Master Language) and Albania-Albanian will be associated

Country admins/Country Editors/SME must have access to their own master languages - because they need to be able to view the content in the master language even before it is published. Also they need to be able to access the associated translation jobs.

8. The languages checked under "Language Visibility in Mobile App" option are only available in mobile apps via API unchecked languages are still available in the CMS and editors can access them.

8. In the “Country Content” listing page, the content with “Albanian” language and “Albania - Albanian” will get listed.
   For an Albanian country role users the “country content” listing will have content from the languages below: master language: Albanian and  country language : Albania - Albanian. They can translate the content from Albanian master language to Albania-Albanian language. They can not edit the Master language Albanian

      a. E.g. for an Albanian Country Editor / SE

      <table><tr><th rowspan="2" valign="top">Albania</th><th valign="top">Albania - Albanian</th></tr>
      <tr><td valign="top">Albanian</td></tr>
      </table>

      b. But mobile users of Albania will have access to only Albania-Albanian.Mobile users of Albania will choose to see the app in Albanian, and the content configured for them will be the one as Albania-Albanian. 

      c. Mobile users will see the content saved as Albania-Albanian

      a. Will not see content associated with Albanian

      d. E.g. for a North Macedonian Country Editor.

      <table><tr>
      <th rowspan="3" valign="top">North Macedonian</th>
      <td valign="top">North Macedonian - Albanian</td></tr>
      <tr><td valign="top">North Macedonian - Macedonian</td></tr>
      <tr><td valign="top">Albanian</td></tr>
      </table>

      e. Mobile users of Albania will choose to see the app in Albanian, and the content configured for them will be the one as North Macedonian-Albanian.

      f. Will not see content associated with Albanian master language.

Summary

1. The country language association is only for mobile user consumption
1. All country role users can access country language and master language
1. Country role users cannot make changes to Master language content
1. Country users requesting for any memsource translation to global admin will be offline and outside of the system.

##### Image Optimization
There is a comprehensive image optimization pipeline to ensure optimal performance and quality for media assets delivered to mobile applications and web interfaces.

**End-to-End Image Process Lifecycle in Drupal**

|Stage|Responsible Tool|Action|
| :- | :- | :- |
|1. File Upload|Drupal Media / File API|User uploads original file|
|2. Trigger Image Style|Drupal Image Style|When an image style URL is requested, Drupal checks if the derivative exists|
|3. Image Processing|ImageMagick Toolkit|Reduces the quality by 85% and maintaining the colorspace of sRGB|
|4. Optimization Pipeline|ImageAPI Optimize + Binaries|Runs jpegtran (for JPEG) or pngcrush (for PNG) → removes metadata, optimizes losslessly|
|5. WebP Conversion|webp|Generates .webp variant for next-gen format|

#### <a name="_yd57pn65yrh"></a>Use cases for designers 
Website Application Link -  <https://www.bebbo.app/>

![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 027](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/ea85d396-fcc6-4792-bf15-5045c2171819)

**Menu Section Pages**    

1. Home  - [https://www.bebbo.app](https://www.bebbo.app/)

2. About Us -[ https://www.bebbo.app/about-us](https://www.bebbo.app/about-us)

3. Privacy Policy - [https://www.bebbo.app/privacy-policy](https://www.bebbo.app/privacy-policy)


#### <a name="_nkh8h79t22wc"></a>For Developers
Development tools helps to create Drupal sites faster and secure.

Composer is a dependency manager for PHP, it is the standard way across many PHP projects to set requirements for external dependencies. You can use it to install and update Drupal's external dependencies.

Drush is the *command line and scripting interface* for Drupal. You can use it to speed up installing, developing, debugging and maintaining Drupal sites.

The Drupal coding standards apply to code within Drupal and its contributed modules.

##### <a name="_mrx7klikdzgh"></a>Administrator
- Created a custom dashboard using custom module

- View now has filters for sorting and filtering data results

- The administrator can establish and assign roles to users

- The administrator has control over the installation and configuration of custom and configuration modules

- Admin enables the necessary views and modules.

###### <a name="_25obrx27gsje"></a>***Country and language definition***
Groups are used to create countries.

Fields that define a country: 

|**Fields**|
| :- |
|Country|
|Country Flag|
|Country Sponsor Logo|
|Country National Partner Image|
|Country Language|
|Master Language|
|Off Load Country|

**Managing language wise permissions:** 

Requirements:

- All Country role users can access Country language content and Master language content

- All Country role users can create Country language content

- All Country role users can participate in the workflow of the Country language content

- Country role users  cannot make changes to Master language content. 

##### <a name="_d2n29nk0litz"></a>Modules

**Key Contributed modules mapped to the functionality**

1. Google Analytics module used to bring an interface for global admin to map the associated credentials
1. Email Notifications was built using Content Moderation Notification
1. Content Moderation & Workflow were built using Core Content Moderation module
1. Role Specific Dashboards and Reports were built using Drupal views & View CSV export
1. Mobile APIs are built as Views REST exports with custom serializer styles in the bebbo_serializer module
1. Global Content Listing & Country Content Listing were built using views.

**Enabled modules**

The full, current list of enabled modules and their versions is maintained in the repository rather than duplicated here:

- Contributed packages and locked versions: [docs/DEPENDENCIES.md](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/DEPENDENCIES.md)
- Custom modules and what each one does: [docs/MODULES.md](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/MODULES.md)
- The authoritative enabled-module list shared by all seven sites: `config/sync/core.extension.yml`
