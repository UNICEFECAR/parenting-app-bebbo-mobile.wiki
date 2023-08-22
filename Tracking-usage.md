
## <a name="_heading=h.tyjcwt"></a>**Firebase**
Firebase is mainly used for tracking usage and app performance. In addition to the default Firebase events, some custom events have been defined in the app to capture all activity. [React Native Firebase](https://rnfirebase.io/) version 15.x is implemented. Firebase Cloud Messaging, Crashlytics and Dynamic Links modules are also used for sending push notifications, analysing crashes and capturing referrer details.

**Track screen views**

Google Analytics tracks screen transitions and attaches information about the current screen to events, it will enable the track metrics such as user engagement or user behavior per screen.

For ex. Child\_detail\_screen, child\_growth, Search, Chatbot, setting, Category\_details, List\_of\_Activities etc.

**User properties**

User properties are attributes to describe segments of user data, such as language preference. These are used for targeting of push notifications and in the analysis of usage.

Out of 25 available, 6 user properties are used: selected country (country), selected language (language), age of the child (ageid), gender of the child (child\_gender), relationship to the child (relationship\_with\_child), if child is premature (is\_premature) and Facebook ID (facebook\_id, which is used only for a specific study at the moment)


**Events**

All custom events, event parameters and user properties are defined in this [document](https://docs.google.com/spreadsheets/d/1Zpy8oaxEQzIJ-qpndxFRG-pSDIiXSlNk9db2XK-rObA/edit#gid=1378350300).
## <a name="_heading=h.3dy6vkm"></a>**Facebook**
Facebook SDK is installed in the app in order to advertise the app on Facebook. iOS version is v12.3.2 and Android version is  v12.3.0 with need of upgradation. A Facebook app is created and owned by UNICEF Business Manager. For ad accounts to be linked to this app, Business Manager account can give permissions, please contact Jacob Hunt from Communications team in HQ.