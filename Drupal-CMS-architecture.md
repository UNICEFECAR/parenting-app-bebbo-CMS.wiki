Key decision to the below architecture was to  ease the adding & managing more countries in future and bring more flexibility in the overall editorial process.

The diagram below explains the architecture in detail.

![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 025](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/b9bc9f5f-d486-4461-86e0-3689fab48ea6)

- From a governance perspective all the countries need to be hosted in a single environment; Drupal uses Group module to separate the country specific content

- The code base and database are shared.

- The APIs are accessible from a single domain URL.

- Using an endpoint from the Drupal website that provides data in HTTP/JSON forms, make it easy to share .

#### <a name="_hvwqiasrn2f"></a>Headless architecture

Headless Drupal is an approach to building Drupal websites, in which Drupal serves as the backend content repository. The front end is built in different technologies and communicates with Drupal via an API.

![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 026](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/5157ae67-0c7a-4b46-a510-9e1fe57ea9c7)

![BeboAppTechArchNew1](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/68944868/ba68fc17-fea7-4426-b12f-c2b4d9dbe407)


#### <a name="_519y1a6nx2jx"></a>Tech stack
Technology stack and versions used to build the application. (Upgrades pending)

|**Drupal Content Management System (9.5.10)**|
| :- |
|<p>**Acquia cloud** </p><p>Cloud Platform is a Drupal-tuned application lifecycle management suite with a complete infrastructure to support Drupal deployment workflow processes from development and staging through to production.</p>|
|<p>**CDN**</p><p>Integrated CMS with CDN the APIs and static assets to be cached in the CDN.</p><p>This API, which provides JSON-formatted content, is comparable to an RSS feed in that it is accessible to the general public.  As long as the content is open source and accessible to anyone, there is no risk in making API public. </p>|
|<p>**Git version control**</p><p></p><p>Git version control will be used on the application code, and all commits will be preserved in a special repository that other UNICEF members can access. </p>|
|**MySQL 5.7**  |
|**PHP 8.1**|