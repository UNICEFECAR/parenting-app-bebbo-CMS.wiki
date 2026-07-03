The key decision in the architecture was adding and managing more countries in the future and bringing more flexibility in the overall editorial process.

The diagram below explains the architecture in detail.

![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 025](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/b9bc9f5f-d486-4461-86e0-3689fab48ea6)

- The CMS is a **Drupal multisite**: seven sites (a default site plus six country sites — Bangladesh, Turkey, Ecuador, PK, Pacific Islands, Zimbabwe) share a single codebase, each with its own database and domain.
- Per-site configuration is managed with **Config Split**: a shared configuration base (`config/sync/`) plus per-site override folders.
- Within a site, Drupal's **Group** module separates country-specific content and editorial access.
- The content APIs are served from each site's own domain. The V1 APIs (`/api/*`) are public read-only; the V2 APIs (`/v2/api/*`) support device-based JWT protection.
- Content moves between environments and sites with **Entity Share**: sites pull published content from production/staging over authenticated channels defined in shared configuration.

#### <a name="_hvwqiasrn2f"></a>Headless architecture

Headless architecture is implemented in which Drupal serves as the backend content repository and the front end is built in different technologies and communicates with Drupal via APIs.

![Aspose Words 85079702-9e20-482d-b7a1-ad07c6feeb12 026](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/24420943/5157ae67-0c7a-4b46-a510-9e1fe57ea9c7)

![BeboAppTechArchNew1](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/assets/68944868/ba68fc17-fea7-4426-b12f-c2b4d9dbe407)


#### <a name="_519y1a6nx2jx"></a>Tech stack
Technology stack and versions used to build the application.

|**Drupal Content Management System (11.3.x)**|
| :- |
|<p>**Acquia Cloud**</p><p>Cloud Platform is a Drupal-tuned application lifecycle management suite with a complete infrastructure to support Drupal deployment workflow processes from development and staging through to production.</p>|
|<p>**CDN**</p><p>Integrated CMS with CDN the APIs and static assets to be cached in the CDN.</p><p>The V1 API, which provides JSON-formatted content, is comparable to an RSS feed in that it is accessible to the general public. As long as the content is open source and accessible to anyone, there is no risk in making the API public. The V2 API adds device attestation and JWT-based access.</p>|
|<p>**Git version control**</p><p>Git version control is used on the application code, and all commits are preserved in a repository that other UNICEF members can access. CI runs on GitHub Actions; deployment targets Acquia Cloud.</p>|
|**MariaDB 10.11 (local DDEV) / Acquia Cloud database (hosted)**|
|**PHP 8.4**|

Full architecture reference: [`docs/ARCHITECTURE.md`](https://github.com/UNICEFECAR/parenting-app-bebbo-CMS/blob/develop/docs/ARCHITECTURE.md).
