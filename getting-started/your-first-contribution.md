# Introduction

Hello! Looks like you've found the road to making your first contribution to Thalia's mobile application. This guide should give you some insight in how this app came to be and why we chose to use [React Native](https://facebook.github.io/react-native/) instead of alternatives.

It all started when Thalia got [IRMA](https://privacybydesign.foundation/irma/) smartcards that could be used for member identification. The committee (Identificaatcie) that regulated this came to the conclusion that user friendly usage of the cards was far from easy. Thus work on a smartphone application started. This application had one purpose: identifying members. It was built using QR codes, [Ionic framework](https://ionicframework.com/) and [Cordova](https://cordova.apache.org/).

Since the Identificaatcie was a fairly small committee the decision was made to merge with the larger Websitecommittee. The technologies used were mostly the same (HTML and JavaScript) and since more advanced plans (calendar etc.) were made for the app better communication was needed. At first this resulted in the Websitecommittee taking over the members and tasks of the Identificaatcie, eventually the committee was renamed to Technicie.

The original ThaliApp was not easy to maintain and built on web technologies, giving it a slow and non-native feel. So we decided to start a rewrite in React Native. And once we released [concrexit](https://gitlab.science.ru.nl/thalia/) in December 2016 the original app that was available stopped working.

Why React Native? For starters: because it's easy and fun (makkelijk en leuk) and that's our motto. But more important: it's multiplatform and written using JavaScript. JavaScript is easy to learn and just _one_ language compared to Swift/Obj-C and Java/Kotlin that are required for native iOS and Android development respectively. The platform is still being developed, is open source and has an active community. Which makes it perfect for our use case. We could've chosen for [Xamarin](https://www.xamarin.com/) or a web app. The first one has a smaller community and uses C#, which is a long way from the tech that we use for concrexit. The second option is not perfect, resulting in a slow app and harder access to device features. [React Native](https://facebook.github.io/react-native/) offered a middle ground between familiar technology and a native experience.

# Technologies

Once we started working on the app we noticed that our app might become so complex that just React Native wouldn't do. So we introduced [Redux](https://redux.js.org/). Redux is a tiny library that enforces the use of a single application _state_. To change this state you can dispatch _actions_. These actions and the state come together in a _reducer_ that returns the new state of the app. To better grasp this concept we encourage you to read [Redux' introduction](https://redux.js.org/docs/introduction/), but it's not required of course.

In addition we added [Redux Saga](https://redux-saga.js.org/) to the mix. This makes the use of application side effects (data fetching, reading a cache etc)  easier. What we basically do is dispatch an action that the saga receives and responds to by dispatching more actions,  and executing side effects. Eventually the saga dispatches an action that is handled by the reducer resulting in a new application state. Sounds confusing? Maybe the [README](https://redux-saga.js.org/) will help.

## Issues

To manage our work we're using GitLab's built-in issues system and some templates. This list contains the bugs, new features and changes that we are planning on doing some time. We can use tags to differentiate types of issues, some may have a higher priority than others for example. You can find our current issue list [here](https://gitlab.science.ru.nl/thalia/ThaliApp-react/issues).

Working on your own issue basically goes like this:
1. Assign the issue to yourself.
2. Create a branch with the issue name/number.
3. Make changes in the code.
4. Create a [Merge Request (MR)](https://gitlab.science.ru.nl/thalia/ThaliApp-react/merge_requests).
5. Solve potential discussions.
6. Someone else will merge your changes once they've been checked.

## Releases

Once in a while we deploy a new version of the app. This is most likely coordinated by the committee's chair. He or she collects all issues that should be included in the release, creates a release branch and tag, writes release notes and makes an announcement. Nothing you should worry about yet :)

# Setting up your environment

Before you can dive into the project you need to setup your development environment.
We're assuming that you have installed Git and a version of Node. Which version you need depends on when you're reading this. Just check the 'Getting started' section in the [README](https://gitlab.science.ru.nl/thalia/ThaliApp-react/tree/master#getting-started) for more details.

Once you have cloned the repository and installed all dependencies you can open the project. At the time of writing there is an awesome [JetBrains discount for students](https://www.jetbrains.com/student/) that offers their products, including WebStorm, for free. But Sublime Text, VS Code or Atom would do too. And if you're not really into IDE's you could just use VIM :shrug:.

# Your first issue

Now that you have the environment ready you can start working on your first issue:

---

~feature ~"priority: low" ~api

### One-sentence description

Add shoe size to user profiles

### Desired behaviour

We would like to know the shoe size of our members so that we can reserve shoes at the bowling alley and skiing resort without asking for the same information each year.

Just like the functionality on [the website](https://gitlab.science.ru.nl/thalia/concrexit/wikis/getting-started/your-first-contribution#your-first-issue) we want to show the shoe size on the public user profiles. Note that it should only be shown when it's available.

Currently the API provided by the website doesn't return the shoe size yet, so it should be added first.

---

Let's analyse this issue:
- It's about users.
- We need to show a field on the user profile.
- It's a field for the shoe size.
- It should be hidden when not available.
- We need to add the field to the users API of the website.

If you don't want to do any work on the website you can use [this branch](https://gitlab.science.ru.nl/thalia/concrexit/tree/first-contribution-implementation). Otherwise you can base your work on [your first contribution to concrexit](https://gitlab.science.ru.nl/thalia/concrexit/wikis/getting-started/your-first-contribution).

And now you're on your own. Solve this issue for us and learn the basic in-and-outs of the ThaliApp. Although you can work on your own branch, please don't make a merge request on our repository, just ask a Technicie member to review your work ;)

## Help I don't know what to do!

We're not horrible people and you're welcome to ask every question you want. ~~However, we prepared hints that you can use if you're stuck. You can find the first one [here](./Your-first-contribution/hint-1).~~ We'll soon prepare some hints :)