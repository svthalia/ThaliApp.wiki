# Introduction

Hello! Looks like you've found the road to making your first contribution to Thalia's mobile application. This guide should give you some insight in how this app came to be and why we chose to use React Native instead of alternatives.

It all started when Thalia got [IRMA](https://privacybydesign.foundation/irma/) smartcards that could be used for member identification. The committee (Identificaatcie) that regulated this came to the conclusion that user friendly usage of the cards was far from easy. Thus work on a smartphone application started. This application had one purpose: identifying members. It was built using QR codes, Ionic framework, Angular and Cordova.

Since the Identificaatcie was a fairly small committee the decision was made to merge with the larger Websitecommittee. The technologies used were mostly the same (HTML and JavaScript) and since more advanced plans (calendar etc.) were made for the app better communication was needed. At first this resulted in the Websitecommittee taking over the members and tasks of the Identificaatcie, eventually the committee was renamed to Technicie.

The original ThaliApp was not easy to maintain and built on web technologies, giving it a slow and non-native feel. So we decided to start a rewrite in React Native. And once we released [concrexit](https://gitlab.science.ru.nl/thalia/) in December 2016 the original app that was available stopped working.

Why React Native? For starters: because it's easy and fun (makkelijk en leuk) and that's our motto. But more important: it's multiplatform and written using JavaScript. JavaScript is easy to learn and just _one_ language compared to Swift/Obj-C and Java/Kotlin that are required for native iOS and Android development respectively. The platform is still being developed, is open source and has an active community. Which makes it perfect for our use case. We could've chosen for Xamarin or a web app. The first one has a smaller community and uses C#, which is a long way from the tech that we use for concrexit. The second option is not perfect, resulting in a slow app and harder access to device features. React Native offered a middle ground between familiar technology and a native experience.



