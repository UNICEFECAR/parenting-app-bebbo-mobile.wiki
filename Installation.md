Once you download [Bebbo](https://www.bebbo.app) from [iOS](https://apps.apple.com/us/app/bebbo/id1588918146) or [Android](https://play.google.com/store/apps/details?id=org.unicef.ecar.bebbo) you can install it on your device. Let us describe how to install the application.

1. First screen you will see is a splash screen.

2. Then select your country.

3. Select your language from the existing languages.  

4. You will get a warning message if you select a Rest of the world. It is just to inform you that vaccinations and health check-up screens will not be customized to a specific country's health system.

5. You can change your selection by clicking on Edit button or continue your selection.

Once you click Continue below APIs will be called: 

* /api/sponsors/{{countryID}}
* /api/basic-pages/{{languageId}}
* /api/taxonomies/{{languageId}}/all

For example: https://staging.bebbo.app/api/sponsors/126 or https://staging.bebbo.app/api/basic-pages/en

6. To continue you must agree to the terms and conditions.

Below APIs will be called after Terms & Conditions screen:

* /api/surveys/{{languageId}}
* /api/faqs/{{languageId}}
* /api/daily-homescreen-messages/{{languageId}}
* /api/milestones/{{languageId}}
* /api/child-development-data/{{languageId}}
* /api/vaccinations/{{languageId}}
* /api/health-checkup-data/{{languageId}}
* /api/standard_deviation/{{languageId}}
* /api/faqs/{{languageId}}
* /api/activities/{{languageId}}
* /api/video-articles/{{languageId}}
* /api/related-article-contents/{{languageId}}/milestone
* /api/pinned-contents/{{languageId}}/vaccinations
* /api/pinned-contents/{{languageId}}/child_growth
* /api/pinned-contents/{{languageId}}/child_development/41
* /api/pinned-contents/{{languageId}}/child_development/40
* /api/pinned-contents/{{languageId}}/health_check_ups
* /api/pinned-contents/{{languageId}}/faq

7. Provide information about your child and select your relationship to the child. 

8. Here you can add more children or edit them.
 