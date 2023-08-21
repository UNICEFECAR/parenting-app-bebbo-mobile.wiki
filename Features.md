## <a name="_heading=h.30j0zll"></a>**Bebbo Features**
|![01  splash screen](https://github.com/UNICEFECAR/parenting-app-bebbo-mobile/assets/1585349/8ae26847-2872-4e3b-8d68-8665e99df97c)|<h2>Splash screen</h2><p>Splash screen shows up once user downloads and launches the app for the first time. The Bebbo and heart logo is displayed as an animation in the screen, and it remains the same for all countries.</p><p>Bebbo would like to send you notifications message pops up for iOS users. User can accept or ignore the message. </p><p>Next pop up is to ask user’s permission to track the activity. Collected information will be sent to Firebase for further analysis. No events will be collected if user does not allow tracking. </p>|
| :- | :- |

|![03  country selection](https://github.com/UNICEFECAR/parenting-app-bebbo-mobile/assets/1585349/79cdedfa-6ab1-4ad8-af91-cb3f1ea86a03)![04  language selection](https://github.com/UNICEFECAR/parenting-app-bebbo-mobile/assets/1585349/36ae9b81-0458-4757-8404-89dfa278b522)|<h2>**Country and language selection screens**</h2><p>Country and language selection screens come first in the app, so that the app contents can load in the selected language variation. Currently there are 14 countries and 24 languages/variations.</p><p>- Country and language lists are hardcoded in the mobile app’s source code. App detects the mobile device's default language and uses it for the UI. Select country and select language labels will also be displayed in the default language. If the language is not detected by the app, then English will be used as a default language. Here are some screen specifics:<br>  Name of countries are displayed in English and in country’s default language.</p><p>- Select your country screen displays list of countries that have launched and “Rest of the world” options.</p><p>- Select your language screen shows the related languages to the selected country.</p><p>- User can select a single option in both the screens.</p><p>- New release must be published in case new country support is needed in mobile apps. Language specific strings are hardcoded in the mobile apps to support all screens text in selected languages.</p><p>- Country or language can also be changed from the Settings screen in online mode. The content will be reloaded if a new language is selected and the previously downloaded content will be deleted. User generated data will remain on the app.</p><p>- <a name="_heading=h.hk054x2gj99o"></a>Dynamic country or language are on the "Embedded content in AppCode" tab.</p><p>- Below APIs will be called after country and language selection:</p><p>/api/sponsors/{{countryID}}<br>/api/basic-pages/{{languageId}}<br>/api/taxonomies/{{languageId}}/all</p><p>e.g: languageId = en, countryID = 126 (for Rest of the World - English)</p><p></p>|
| :- | :- |

|<p><h3>**Walkthrough screens**</h3></p><p>Multilingual text and images are embedded with the app code.</p>|
| :- |
|<img width="1021" alt="Walkthrough screens" src="https://github.com/UNICEFECAR/parenting-app-bebbo-mobile/assets/1585349/e7950ac5-3f46-4aff-8353-f3ca2b65b5dc">|
| :- |


|![A screenshot of a blue screen

Description automatically generated with low confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.002.png)|<p><h3>**Terms and Conditions** </h3></p><p>Terms and Conditions screen is displayed in the selected language and is available on offline mode. It is required to check first and second checkboxes that prove acceptance of Terms and Conditions and Privacy Policy of Bebbo in order to proceed with viewing Bebbo content. </p>|
| :- | :- |


|![11  loading (with logos)](https://github.com/UNICEFECAR/parenting-app-bebbo-mobile/assets/1585349/12a73a0a-4946-4155-a39a-6e099f06d80d)|<p>[**Loading screen**](https://xd.adobe.com/view/b55c16fe-946f-4794-86f6-408b16e2bd42-e00f/screen/99b57749-432d-495b-822e-8b4657d577cf/)</p><p>Images of sponsors and national partners are displayed as per selected country. UI elements remain the same for all countries except images of sponsors & images of national partners.</p><p><br>While on this screen, app content except embedded media will be downloaded in the background. Below APIs will be called to load the content:</p><p>- /api/surveys/{{languageId}}</p><p>- /api/faqs/{{languageId}}</p><p>- /api/daily-homescreen-messages/{{languageId}}</p><p>- /api/milestones/{{languageId}}</p><p>- /api/child-development-data/{{languageId}}</p><p>- /api/vaccinations/{{languageId}}</p><p>- /api/health-checkup-data/{{languageId}}</p><p>- /api/standard\_deviation/{{languageId}}</p><p>- /api/faqs/{{languageId}}</p><p>- /api/activities/{{languageId}}</p><p>- /api/video-articles/{{languageId}}</p><p>- /api/related-article-contents/{{languageId}}/milestone</p><p>- /api/pinned-contents/{{languageId}}/vaccinations</p><p>- /api/pinned-contents/{{languageId}}/child\_growth</p><p>- /api/pinned-contents/{{languageId}}/child\_development/41</p><p>- /api/pinned-contents/{{languageId}}/child\_development/40</p><p>- /api/pinned-contents/{{languageId}}/health\_check\_ups</p><p>- /api/pinned-contents/{{languageId}}/faq</p>|
| :- | :- |


|![12  enter child data](https://github.com/UNICEFECAR/parenting-app-bebbo-mobile/assets/1585349/2c952dbf-215f-46ea-94c1-6f11f2cd6e6a)![15  add brother sister](https://github.com/UNICEFECAR/parenting-app-bebbo-mobile/assets/1585349/c2e6e2e9-077a-46f5-8f6f-e2ef1a964ea8)|<p><h3>**Enter child & parent details**</h3></p><p>Users see two options to create child profile(s).</p><p>1. They can add child and parent data manually. UI elements may vary based on user’s selection.</p><p>- Add DOB in the past or present.</p><p>- Check “Baby born prematurely” checkbox if baby was born earlier than 37 weeks of pregnancy.</p><p>- Add original due date. It is a date when parents expected child to be born.</p><p>- Enter child’s name.</p><p>- Select gender.</p><p>- Add relationship to the child. Gender selection will be added if you choose other caregiver or service provider.</p><p>- Add expected due date in future. (In this case, “Baby born prematurely” checkbox is disabled)</p><p>2. Import data. They can upload previously stored app profile from Google drive or local file system and import it.</p><p></p><p>Click continue button once profile is ready. In a new screen user can edit or add new child details. Click continue to finish onboarding process. Loading screen will be displayed. Content will be downloaded according to entered child details based on the child age (child's current month) and gender. Newborn child data will be downloaded if user entered future date. Previous age periods’ content will not be downloaded but future a few proceeding age periods’ content will download.</p><p><br>Below are the field validations:** <br>Child DOB/expected due date – required field. User can select past/present/future date. If the selected date is in the past or present, then it is considered as a child DOB. If it is in the future, then it is considered as an expected due date. In the past user is allowed to select date only up to 6 years but in future up to 9 months.<br> <br>Baby born prematurely – optional field.</p><p> <br>Original due date – required field. It should be later than the child DOB and up to DOB plus six months. Child is premature if it was born before 37 weeks of pregnancy. Child will not be considered as premature if he or she was born between 38-42nd week of pregnancy. This information is provided when user taps on the (i) icon.<br><br>The difference between original (expected) and actual birth date should be at least 4 weeks if parent marks baby as premature.</p>|
| :- | :- |

|![A screenshot of a phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.005.png)|<p><h3>**Side menu**</h3></p><p>Side menu contains below menu items:<br>Home, Notifications, Tools (Child development, Vaccination, Health check-ups and Child’s growth), Chat, Favorites, Settings, Share, User guide, About us, Write to us, Feedback, Bebbo? Rate it, Privacy Policy, Donate for Bebbo (only available in Greek)</p><p></p>|
| :- | :- |










|![](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.006.jpeg)|<p><h3>**Home screen** </h3></p><p>**Header bar**</p><p>- User can select active child by clicking Baby image on top right corner and tap a child from the list.</p><p>- Bell icon displays received notifications.</p><p>- Edit button is available to update or delete user’s profile. User will see an option to add child data if he or she has entered pregnancy details like due date and opens app after due date.</p><p><br>**Content area contains:**</p><p>- Current month’s development period details and related videos. Placeholder image will be displayed if used in offline mode.</p><p>- Daily reads section to show today's game and today's advice as per child age. Child age specific content may not be visible if user opens app on offline mode. </p><p>- Daily notification</p><p>- Child’s development banner to redirect user to the Child development screen.</p><p>- Games banner to redirect user to the Games screen.</p><p>- Advice banner to redirect user to the Advice screen.</p><p>- Tools (child’s growth, vaccination, and health check-up) buttons to redirect user to an appropriate tool.</p><p>- Survey button to redirect user to a Google form to fill the survey details.</p><p></p><p>**Survey**</p><p>A button to take survey is displayed on home screen when there is an internet connection. It opens Bebbo user survey screen in Google docs. The URL is configured in the backend.</p><p></p><p>**Bottom navigation bar** </p><p>It is available throughout the application to let user navigate to the Home, Games, Tools, Advice and Development screens. Tools menu displays links to Vaccination, Health check-ups and Child’s growth screens.</p><p></p><p>**Network**</p><p>User will see a popup message, “Do you wish to sync data now?”, to download the latest data if app was started on offline mode and good network is detected after landing on home page.<br>The same applies when the child is about to move next age period and app has not downloaded the relevant content.</p>|
| :- | :- |


|![A screenshot of a cellphone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.007.jpeg)|<p>[**Advice screen**](https://xd.adobe.com/view/b55c16fe-946f-4794-86f6-408b16e2bd42-e00f/screen/a8827df8-ee73-447c-8c84-067a2d37e9be/)</p><p>Several advice articles including video articles are displayed in the screen where user can select or unselect one or more category buttons. The screen has a pop-up message for the first-time users "To choose Advices of your interest click on the relevant buttons or search for keywords". Single video article will be displayed after each 5 articles. Articles can be filtered by selecting one of the six categories. User can also switch category from the same screen or select multiple categories at the same time. User can search any keyword within the articles (growth, dev period, vaccine, and HC).<br><br>- Advice screen displays articles according to the child data.<br>- Advice articles for the 1st month are displayed if user has not added child data but added pregnancy details. <br>- User can share articles with friends via available social media networks or messages.</p><p>- Adding to favorites will pin the article to favorites screen.</p><p>- Three related articles are displayed in total.</p><p>**Network**</p><p>Application downloads all images which are displayed on Advice screen if user has internet connection. Images will be downloaded if they are not already in the cache.</p>|
| :- | :- |


|![A screenshot of a cellphone

Description automatically generated with low confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.008.jpeg)|<p><h3>**Search in Advice screen**</h3></p><p>- User can search any word in the Advice screen. The results will show matching articles that have been previously downloaded. <br>- Search is performed only on the active categories. By default, all categories are active unless any one of the categories is selected.</p><p>- Search results need to be improved and sorted better.</p><p></p>|
| :- | :- |


|![](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.009.jpeg)|<p><h2>**Advice article details**</h2></p><p>- Advice articles include title, image, summary, and body text.<br>- Related articles will be displayed at the end of the articles. The link to related articles is set in CMS. The app displays random advice articles from the same category if related article are not set.</p><p>- Related video articles are displayed afterwards if there are any published. The link to related video articles is set in CMS. The app displays random video articles from the same category if related video articles are not set.<br>- At the bottom of the screen user can select advice categories. Tapping on one of the categories takes user to the Advice screen and articles will be filtered by the selected category.<br>- User can share article details with friends via available social media networks or via messages.<br>- Adding to favorites will pin the article to the favorites screen.</p><p></p>|
| :- | :- |


|![A picture containing text, font, number, screenshot

Description automatically generated](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.010.jpeg)|<p>[**Notifications**](https://xd.adobe.com/view/b55c16fe-946f-4794-86f6-408b16e2bd42-e00f/screen/5efcb91d-6b48-46b1-9020-d3194b8f5af5/)</p><p>Notifications are designed for alerting users on important vaccinations and health check-ups based on the national calendar and to remind them on adding measurements and tracking developmental. </p><p>- Notifications are divided into the following groups: Child’s growth, Child development, Vaccination, Health check-ups.</p><p>- Notification link redirects user to a related development tool screen.</p><p>- Single or multiple notifications can be deleted at a time.</p><p>- User can mark notification as read and notification count will be reduced. </p><p>- Each notification is pushed to the device on the date it is scheduled. </p><p>- User can enable/disable notifications in Settings</p><p>- All text messages are set in the language file. And message configuration (vaccine name, age period) comes from the CMS and downloaded via APIs.</p>|
| :- | :- |
|Notification up are received on different times based on the type: ||

|**Period**|**Notification text**|**Timing based on Child Age taxonomy**|**Redirect to**|
| :- | :- | :- | :- |
|1st month to 12 months periods|Track development of your child|7<sup>th</sup> day of the age period|Child Dev.|
||Check which milestones have your child reached in this period|7 days before the end of the age period|Child Dev.|
|For 13-18 months and onwards|Track development of your child|7<sup>th</sup> day of the age period|Child Dev.|
||Check which milestones have your child reached in this period|7 days before the end of the age period and every 2 months for periods longer than 3 months (from 13-18 months period onwards)|Child Dev.|

|||
| :- | :- |

|**Period**|**Notification text**|**Timing based on Child Age taxonomy**|**Redirect to**|
| :- | :- | :- | :- |
|1st month to 12 months periods|Update growth measures|At the end of the age period (if not already entered)|Add new measurement|
|For 13-18 months and onwards|Update growth measures||Add new measurement|
||Update growth measures|At the end of the age period and every 2 months for periods longer than 3 months (if not already entered)|Add new measurement|

|||
| :- | :- |

|**Period**|**Notification text**|**Timing based on Vacc. Age Period taxonomy**|**Redirect to**|
| :- | :- | :- | :- |
|1st month to 12 months periods|Schedule a visit to the doctor|At the beginning of the vaccination age period|Health Check-up Add Reminder|
||In this period (child name) should receive vaccine:|At the beginning of the vaccination age period|Vaccination, Upcoming tab|
|For 13-18 months and onwards|Schedule a visit to the doctor|At the beginning of the vaccination age period|Health Check-up Add Reminder|
||In this period (child name) should receive vaccine:|At the beginning of the vaccination age period|Vaccination, Upcoming tab|

|<p><br>Please note, notification configuration for the vaccination and health checkup should be taken from the Vaccination Age Periods taxonomy in the CMS while for growth and child development, the configuration from the Child Age taxonomy is used.</p><p></p><p>**User set reminder notifications**</p><p>User can set up reminder notifications for Vaccinations and Health check-ups. These are received at the date and time set by the user. Each reminder adds 3 notifications:</p><p>- First at a time of reminder setup. </p><p>- Second at a time of reminder execution.</p><p>- Third at a time of scheduled vaccination (VC) or health check-up (HC).</p><p></p><p>When user sets a reminder, its details will be accessible on Vaccination and Health Check-up screens by using the edit button. While editing the reminder user can also delete it. </p><p></p>||
| :- | :- |


|![A screenshot of a phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.011.jpeg)|<p>**Setting up a reminder**</p><p>Pair of date time pickers are used to set up a reminder: one is for the time of vaccination or health check-up and another one is for the reminder.</p><p>Example: Let’s say today user sets up reminder for 10th of March and has scheduled VC on 15th of March. So below notifications will be generated:</p><p></p><p>1. Today user will see the reminder notification in the notifications screen. Below message will be shown on Notifications screen: "Reminder has been set for the vaccination on 10<sup>th</sup> March".</p><p></p><p>2. On 10<sup>th</sup> of March user will see one local notification and one notification on the Notifications screen. Below message will be shown on local notification and notifications screen: "Vaccination has been scheduled on 15th March".</p><p></p><p>3. On 15<sup>th</sup> of March user will see another notification to add VC details. Below message will be shown on the Notifications screen: "Vaccination has been scheduled on 15th March, Please enter vaccination details".</p><p></p><p>On the Vaccination and Health Check-up screens, both dates are displayed.</p>|
| :- | :- |




|![A screenshot of a phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.012.jpeg)|<p><h3>**Chat**</h3></p><p>This feature allows users to communicate with Bebbo in interactive way to find answers for their questions. It provides additional level of support for parents**.** The feature works on online or offline modes. Chatbot asks questions in sequence:</p><p>1. First main categories are asked.</p><p>2. Concern areas are displayed.</p><p>3. Question list is displayed. </p><p>4. User can select any questions and accordingly answer is displayed.</p><p>5. Some answers redirect user to a specific article. </p><p>6. Suggested answers have the options to go back to a previous selection.</p>|
| :- | :- |


|![A screenshot of a baby

Description automatically generated](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.013.jpeg)|<p><h3>**Tools: Child development**</h3></p><p>**-** Selection bar is displayed on top for each development period, so user can check milestones for other months.<br>- Default development period is different for the premature child. <br>- Small badge is displayed for a premature child.**<br>- Child development period video is shown.<br>- Status of the development period milestone with completed % is displayed.<br>- List of milestones are present with checkboxes. User can click on a checkbox to mark it as complete or vice versa.</p><p>- Most milestones have related video, games, and related advice articles to suggest how parents can support achieve them.</p><p>` `- Adjusted development period should display in case child was born prematurely.</p><p></p>|
| :- | :- |


|![A screenshot of a cell phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.014.jpeg)|<p>Tools: [**Vaccination**](https://xd.adobe.com/view/b55c16fe-946f-4794-86f6-408b16e2bd42-e00f/screen/901775cf-bb36-4b0d-a0e0-c28b067487c7/)</p><p>- Vaccination summary is displayed on top of the screen.</p><p>- List of upcoming and previous age periods’ vaccinations are displayed in two tabs : Upcoming and Previous</p><p>- ‘Enter vaccination data’ button takes sure to New vaccination entry form</p><p>- Most vaccines are linked to a related article</p><p>- Set vaccination reminder’ button takes to Set reminder form</p><p>- User can edit/delete the already added vaccination details.</p><p>- User can edit existing vaccination reminders. Delete button is also available on the Edit reminder screen.</p><p>- Overdue vaccines are marked with an alerting icon</p>|
| :- | :- |


|![A screenshot of a cell phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.015.jpeg)|<p>Tools: [**Health check-up](https://xd.adobe.com/view/b55c16fe-946f-4794-86f6-408b16e2bd42-e00f/screen/51d2bb93-5ec2-47ac-931a-81b33fd5d49f/)**s**<br>- List of past and upcoming health check-ups are displayed.</p><p>- Set health check-up reminder button is available for the current health check-ups. </p><p>- User can edit existing health check-up reminders. Delete button is also available on the Edit reminder screen.</p><p>- User can add/update/delete Doctor visit data (height, weight, vaccinations details).<br>- Related advice articles are available for each checkup.<br>- Additional health check-ups can be added  - if current age period has a check up entered, then following ones are considered as additional checkups for that period.</p><p></p><p>**Vaccination and health check-up validation:** </p><p>Vaccine can be only given at a time of health checkup. But Health checkup may or may not have vaccination.</p><p><br>Vaccination remains red until user selects it as “received” in specific period. Once it is checked for the period color will turn to green.<br> <br>Vaccination details are linked with the health check-up. When user enters vaccination details it also asks for the health check-up details to be updated. <br> </p><p>Health check-up remains red until user fills all the details except doctor’s comment. Once user has entered all the required details including measurement and vaccination (if it’s linked to the health check-up) it will be marked as green. <br> <br>All entered details (measurement or vaccination) on the health check-up will be synced with their respective tools.</p>|
| :- | :- |


|![A screenshot of a cell phone

Description automatically generated with low confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.016.jpeg)|<p><h3>**Tools: Child’s growth**</h3></p><p>**<br>- Child’s birth notification is displayed on top to remind parent if birth details are not added<br>- Growth chart logic is different for the premature child.<br>- If child is premature, small badge is displayed to suggest provided information is based on premature**<br>- Growth measurements are displayed in 2 charts: Weight for height and Height for age<br>- Last recorded measurement is displayed on the screen. <br>- User can see all measurements in a list that is also the first step to add/update/delete previous records.</p><p>- User can add a new measurement.</p><p>- Related advice articles are displayed below measurement details for non-premature child on Child’s growth screen. </p><p><br>**Info based on measurements:**<br>- Marker will be displayed on the chart based on entered measurement if child is not premature. </p><p>- Summary is displayed for both charts as per standard deviation data. </p><p>- Child’s actual age is considered based on due date if child is premature.</p><p>- Both the charts along with summary will be displayed.<br>- Interpreted text is displayed based on below calculations.</p><p><br>**Calculations:**<br>Height for weight and weight for height<br>1\. Between sd2neg and sd2 - It will display good interpretations text.<br>2\. Between sd2neg and sd3neg - Display warning interpretations text.<br>3\. Less than sd3neg - Emergency interpretations text will be displayed.<br>4\. Between sd2 and sd3 - Display warning interpretations text.<br>5\. Greater than sd3- Emergency interpretations text will be displayed.</p><p>**Add a measurement**</p><p>Pop-up message is added to guide user on height weight add screen.</p><p>The minimum and maximum values come from WHO growth charts for children 0-5 years old. </p><p>- Allowed max weight is 29kg</p><p>- Allowed max height is 126 cm </p><p></p>|
| :- | :- |


|![A screenshot of a cell phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.017.jpeg)|<p>**Games**</p><p>- Games are grouped by age period, the current for the child is selected by default. If user has entered pregnancy details, 1<sup>st</sup> month is selected automatically.</p><p>- 4 different game domains (socio-emotional, cognitive, language and communication, motor) are available to filter games</p><p>- Games are linked to milestones so users can see which games support achievement of a milestone. Pending milestone linked games are displayed on top as recommended games with Track Milestone link which redirects to development milestone screen. Games which are related to non-complete milestone is displayed as suggested and other games are displayed down below. </p><p>- Game period selection logic is different for a premature child. </p><p>- Small badge is displayed for a premature child.</p><p>- User can share games with friends via available social media network or via messages.</p><p>- Games can be added to favorites screen.</p><p>App fetches all domains, tags and games and stores in the mobile database for later use. When any update is available, app fetches changes and saves them on the database.</p><p></p>|
| :- | :- |


|![A screenshot of a cell phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.018.jpeg)|<p><h3>**Game details**</h3></p><p>- Title, summary, its contents and images are displayed.</p><p><a name="_heading=h.dssj55hr0ny4"></a>- User can share games with friends via available social media network or via messages.<br>- Related Games section displays other games which are linked on the CMS. If some related games are not previously downloaded in the app, they will not be displayed. If no game is linked on the CMS, it displays random games from the same category appropriate for the age. Total of three related games are displayed.</p><p>- There is an option to switch to other games in other categories.</p><p></p>|
| :- | :- |


|![A screenshot of a phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.019.jpeg)|<p><h3>**Child details management**</h3></p><p>- User can view all children’s details with links to editing or switching between profiles.</p><p>- Activated child is displayed on top.<br>- User can add a sister/brother or an expected child.<br>- Parent’s details are shown in the bottom section along with edit button.<br>- Name can be up to 30 characters.</p><p></p>|
| :- | :- |


|![A screenshot of a computer

Description automatically generated with low confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.020.jpeg)|<p><h3>**Add/edit child**</h3></p><p>- Profile picture can be added once user gives permission to access phone’s camera or gallery. When user clicks on add or Update child photo, camera and gallery options will be displayed to add a pictures. Users can select a camera option to capture the photo and set it as a child’s picture. Users can select a gallery option to pick any photo from the mobile app’s gallery and set it as a child picture. Child photos are saved in a mobile app so users can add/update/delete them anytime. Camera and gallery pictures are not exported or imported from the backup file.</p><p>- Form is displayed to enter child data such as name, gender, and birth details.<br>- Delete button is available on top right corner on “Edit child’s profile” screen. Last child data can’t be deleted. <br>- App downloads content related to the new child’s age period when a new child is added.<br>- Any child data modification requires app content or tools data to be updated.</p>|
| :- | :- |



|![A screenshot of a phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.021.jpeg)![A screenshot of a phone

Description automatically generated with low confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.022.jpeg)|<p><h3>**Settings** </h3></p><p>- User can enable or disable app notifications all together or those linked to a specific tool.  </p><p>- Data saver mode is available for users who do not want to download media and just want to see the content.<br>- Download update button is present in case user wants to download any updated content manually. (Otherwise the app regularly downloads any updates to the existing content as per defined periodicity and also downloads content for the new age period child enters)<br>- Download all data button is also available to download all advice articles and images for the complete offline mode.<br>- Change country and language section works when user has internet connection. It downloads data for all children based on selected country and language. Old language content will be purged. User will be redirected to the home screen once process is complete.</p><p>- Import/export functionality can be done using Google Drive or file manager. The backup file includes favorites & child data. Growth, development period, HC, HC/VC reminder data can be imported in any languages, but vaccination data will only be imported in the same language as it was exported.</p>|
| :- | :- |



|![A picture containing text, screenshot, website, human face

Description automatically generated](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.023.jpeg)|<p><h3>**Favorites**</h3></p><p>The feature purpose is to save content to easily access them later. Each article and game has a star icon button to add them to the Favorites and to remove.</p><p>- Favorites screen displays Advice articles and Games in two different tabs accordingly.<br>- User can share an advice article or a game with friends via available social media networks or via messages.<br>- Items can be removed from the Favorites screen by clicking Remove button.</p>|
| :- | :- |


|![A screenshot of a phone

Description automatically generated with medium confidence](Aspose.Words.e1265e53-5f8e-4e63-b062-0d73e9a847f8.024.jpeg)|<p><h3>**Share functionality**</h3></p><p>This feature is used to share the link to the app store or to a specific content via common channels including SMS, social networks, and messengers.</p><p>Users can share links to App Store and Play Store by clicking on the share icon on the about us page or from the side menu. App URL is hardcoded in a mobile app. This feature increases the app popularity and increases its users. For Android and iOS different links are configured in the mobile app.</p><p>- Users can also share specific articles and games by clicking on the Share button provided. There are some constraints: Shared article or game is opened in the other user device if the same child age data is available. If it's not available, then no article data popup is displayed.</p><p>- <a name="_heading=h.qds5lsbr1kg"></a>If the app is not installed in the device, then the user is redirected to the respective stores to download the app.</p><p></p>|
| :- | :- |


[**User guide**](https://youtu.be/qfofUn4eK2c) takes parents to the YouTube videos or a text-based manual in the selected language. The link is defined in the CMS. 

<a name="_heading=h.grihq0oi26b5"></a>[**Feedback](https://xd.adobe.com/view/b55c16fe-946f-4794-86f6-408b16e2bd42-e00f/screen/ab050613-b6ac-40ef-906e-1700d02640eb/)** redirects user to a Google form where he or she can provide some feedback.
