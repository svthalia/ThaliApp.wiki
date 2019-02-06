# Introduction
When introduced to a new software project, it can be quite hard to understand the infrastructure that is already there, and how everything works (together). This page is meant to explain the workings of the ThaliApp to someone new to the project, in order for them to get up to speed faster. This way, they spend less time sifting through the code and discovering the ins and outs of the frameworks we use, so they can spend more time on the fun part: developing the app and improving it.

# The main pillars of the ThaliApp
For the main functionality of the app, we use four different 'constructions': _components_, _actions_, _reducers_ and _sagas_. This section will explain what these are and what each of them does. Before you read this section, though, we recommend you read the chapter _The Basics_ of the [https://facebook.github.io/react-native/docs/tutorial](React Native documentation).

## Components
Components in the ThaliApp are not very different from what you have already read in the React Native documentation. All our component can be found in the `app/ui` folder of the ThaliApp repository. This folder is divided into three more directories:

* `style`, which contains some global style-related things, like a custom `StyleSheet` object and a collection of `Colors` we use in the app.
* `screens`, which contains all full screens the app has to offer. Examples of screens are `LoginScreen`, `EventScreen` and `CalendarScreen`.
* `components`, which contains all smaller subcomponents that can be used throughout the app, like a `StandardHeader`, `CardSection` or an `ErrorScreen`.

Since all of this is relatively straight-forward, we will quickly move on to the stuff not mentioned in the React Native tutorial.

## Redux & State
Since we want the user to be able to perform actions in the app, simple static components are not enough for us. Therefore, we introduce a new framework `Redux` and its most important concept: _state_. Not just a state for each component, as shown in the React Native tutorial, but an app-wide, global state, which contains all information about the app as of that moment. This information can range from the session status of the user (i.e. whether the user is logged in, what his/her authentication token is, etc) to the event details that should be displayed if the `EventScreen` is opened.  
In a special function, most of the time called `mapStateToProps`, we can map fields in our global state to the props of a component. This way, the components can render accordingly.

To give you an example, take the following code which represents the `EventScreen`. Among other things, our global state stores the details of the event to be shown, but also whether the event was loaded correctly. In order to use this information in the `EventScreen` component, we used the following code:

```javascript
import { connect } from 'react-redux';

class EventScreen extends Component {
  render() {
    if (this.props.status === 'initial') {
      // Show initial screen with loading indicator
    } else if (this.props.status === 'success') {
      // Show event detail using this.props.data
    } else {
      // Show error screen
    }
  }
}

EventScreen.propTypes = {
  data: PropTypes.shape({ /* ... */ }).isRequired,
  status: PropTypes.string.isRequired,
  // and more
};

const mapStateToProps = state => ({
  data: state.event.data,
  status: state.event.status,
  // and more
});

const mapDispatchToProps = dispatch => ({
  // will be explained later
});

export default connect(mapStateToProps, mapDispatchToProps)(EventScreen);
```

This `connect` function is basically the glue between React Native and Redux. Using the`connect` and `mapStateToProps` functions, we can extract certain variables out of our state and connect them to our component. As you can see in the example above, we pass the `data` and `status` variables to our props, and we can access them in the component. This way, we don't necessarily have to pass the props using the parent's JSX, but we can extract them from the state directly.  
_Note: in our directory structure, we separate the mapStateToProps, mapDispatchToProps and connect functions from the actual component, in a separate file called the 'Container'_

In order to interact with the app, we have to be able to modify our global state (and in turn, the components will be rendered differently as well). To do this, we will dive into _actions_.

## Actions
Actions are, as you would expect, actions that can be performed. Anything ranging from a press on a button or a background task in the app is initialized using an action.  
But what are actions? In Redux, actions are JavaScript objects that can be _dispatched_. Example actions look like this:

```javascript
export const EVENT = 'EVENT_EVENT';
export const FETCHING = 'EVENT_FETCHING';
export const SUCCESS = 'EVENT_SUCCESS';

export function event(pk) {
  return {
    type: EVENT,
    payload: { pk },
  };
}

export function fetching() {
  return {
    type: FETCHING,
  };
}

export function success(eventData, eventRegistrations) {
  return {
    type: SUCCESS,
    payload: { eventData, eventRegistrations },
  };
}
```

In this case, `event` is an action that starts the loading of an event, `fetching` is used to indicate an event is loading and `success` is the action that is dispatched when an event is successfully loaded. An action always has a type, which should be unique throughout the app. Therefore, we add a prefix to the action type with the corresponding module name.  
Another thing we see in actions is that they can contain a payload, though it's not required. This payload can be used to pass along extra information, like which event has to be loaded, or the contents of a server response.

As we stated above, to use actions, we have to _dispatch_ them. To do this, we use the `connect` function again, with its second argument: `mapDispatchToProps`. Instead of the state, this function receives the dispatch function as its argument. The `mapDispatchToProps` function returns an object with functions, all of which will be added to the component's props. For instance, a simple version of the EventScreen would look like this:

```javascript
import { connect } from 'react-redux';
import * as eventActions from '../../../actions/event';
import * as registrationActions from '../../../actions/registration';

class EventScreen extends Component {
  render() {
    if (this.props.status === 'initial') {
      // Show initial screen with loading indicator
    } else if (this.props.status === 'success') {
      return (
        <View style={styles.container}>
          <Text style={styles.title}>{this.props.data.title}</Text>
          <Text style={styles.description}>{this.props.data.description}</Text>
          <View style={styles.registrationActions}>
            <Button
              color={Colors.magenta}
              title="Register"
              onPress={() => this.props.register(this.props.data.pk)}
            />
          </View>
        </View>
      );
    } else {
      // Show error screen
    }
  }
}

EventScreen.propTypes = {
  data: PropTypes.shape({ /* ... */ }).isRequired,
  status: PropTypes.string.isRequired,
  // and more
};

const mapStateToProps = state => ({
  data: state.event.data,
  status: state.event.status,
  // and more
});

const mapDispatchToProps = dispatch => ({
  refresh: pk => dispatch(eventActions.event(pk)),
  register: event => dispatch(registrationActions.register(event)),
  // and more
});

export default connect(mapStateToProps, mapDispatchToProps)(EventScreen);
```

As can be seen, we add two functions `refresh` and `register` to the component's props by defining it in `mapDispatchToProps`. When we call `this.props.register`, we actually dispatch the `register` action we defined somewhere else.

However, even though we can now dispatch actions to indicate we want something to change, we don't actually touch the state yet. To actually modify the state, based on our actions, we have to use _reducers_.

## Reducers
Reducers are functions that 'catch' all actions that are dispatched, and then react accordingly. As with the actions, we define a reducer for each of the modules we have, and each reducers only handles the actions corresponding to that module.

A reducer receives two arguments: `state` and `action`. `state` is the current state for that module, and `action` is the action that was just dispatched. Note that each reducer receives every action dispatched in the app, so it is up to the reducer to filter out the relevant actions. The return value of the reducer is the new state, updated because of the action. For each reducer, we also define an initial state, which is loaded upon the start of the app.  
Let's look at the `events` reducer to show an example of a reducer.

```javascript
import * as eventActions from '../actions/event';

const initialState = {
  data: {
    pk: -1,
    title: '',
    description: '',
    // and more
  },
  registrations: [],
  status: 'initial',
  loading: false,
  showFields: false,
};

export default function loadEvent(state = initialState, action = {}) {
  switch (action.type) {
    case eventActions.FETCHING: {
      return {
        ...initialState,
        loading: true,
      };
    }
    case eventActions.SUCCESS:
      return {
        ...state,
        data: action.payload.eventData,
        registrations: action.payload.eventRegistrations,
        status: 'success',
        loading: false,
        showFields: false,
      };
    case eventActions.FAILURE:
      return {
        ...state,
        status: 'failure',
        loading: false,
        showFields: false,
      };
    case eventActions.DONE:
      return {
        ...state,
        loading: false,
      };
    default:
      return state;
  }
}
```

We look at the `type` of the action to know what we should do with it. That's why it's so important that each action specifies a unique type. Then we update the state accordingly, either with predefined values like the `status` or `loading` fields, or with information contained in the action like `eventData` or `eventRegistrations`. Whenever an action type is not relevant for this reducer, we simply return the state that was passed to the reducer, so we maintain the current state for this module.

In `reducers/index.js`, we combine all these reducers and tell Redux that all our reducers have to receive an action. It also combines all reducers into our global state, so we can access it in `mapStateToProps`. Maybe you still recognize the `data` and `status` fields that we included in the EventScreen, using `state.event.data` and `state.event.status` respectively.

Now that we know how to perform actions and handle them to change our state, we can add interaction to the app. However, many actions are more complex than just changing the way a component renders or navigating to another component. Things like retrieving data from the website, for example. In order to handle these actions in a neat way, we introduce a new layer between the actions and the reducers, called _sagas_.

## Sagas
Sagas are functions that should be run in the background, and perform complex (or at least, non-trivial) tasks. More specifically, sagas handle all effects that happen outside of the app. For instance, HTTP requests are handled by sagas, as are file system operations. Just like reducers, they can be initialized using actions. In its turn, a saga can dispatch new actions, too, that are then caught by the reducers to change the state.

A simple instance where we use sagas is the login screen. When a user presses the login button, we dispatch the `login` action. This is then caught by the `signIn` saga, which handles everything that should happen when a user wants to login. The (simplified) `signIn` saga is displayed below.

```javascript
import {
  call, put, takeEvery,
} from 'redux-saga/effects';
import { AsyncStorage } from 'react-native';
import Snackbar from 'react-native-snackbar';
import { Sentry } from 'react-native-sentry';

import { apiRequest } from '../utils/url';
import * as sessionActions from '../actions/session';
import * as pushNotificationsActions from '../actions/pushNotifications';

function* signIn(action) {
  const { user, pass } = action.payload;

  const data = {
    method: 'POST',
    headers: {
      Accept: 'application/json',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      username: user,
      password: pass,
    }),
  };

  try {
    const response = yield call(apiRequest, 'token-auth', data);
    const { token } = response;

    yield call(AsyncStorage.multiSet, [
      [USERNAMEKEY, user],
      [TOKENKEY, token],
    ]);
    yield put(sessionActions.signedIn(user, token));
    yield put(sessionActions.fetchUserInfo());
    yield put(pushNotificationsActions.register());
    Snackbar.show({ title: 'Login successful' });
  } catch (e) {
    yield put(sessionActions.tokenInvalid());
    Sentry.captureException(e);
    Snackbar.show({ title: 'Login failed' });
  }
}

function* sessionSaga() {
  yield takeEvery(sessionActions.SIGN_IN, signIn);
  // And more
}

export default sessionSaga;
```

As you can see, plenty of things happen here. Let's start at the bottom. We expose the `sessionSaga`, which is a combination of sagas like the `signIn` one we defined above. The `sessionSaga` in its turn makes sure the correct sagas are called for each action, using the `takeEvery` function. In this case, we catch each action with type 'SIGN_IN', and make sure they are passed to the `signIn` saga.

Now, the `signIn` saga is where the real fun begins. We can do multiple things to achieve the goal of the saga. For example, we can `call` functions like `apiRequest` for sending requests to the website or `AsyncStorage.multiGet` or `multiSet` to write to or read from our device storage. Typically, these function calls are the reason we need to use a saga, as we want to fetch some data from one resource or another. Another thing we can do is dispatch more actions by using the `put` function. This works exactly the same as the `dispatch` function we saw earlier.

Besides the saga functionality we use in this example, we can do other things like `select`ing certain values directly from the state, `delay`ing further execution for a specified amount of time and using `take` to wait until a certain action is dispatched. To see these in action, you can look through all the sagas we defined in the `app/sagas` directory.

Now we know all about the state and how it is used and manipulated, most of the functionality of the ThaliApp is now explained. We go into a little more detail for some other, specific use cases like translation and navigation below. However, you now know all about the basics of the app and its infrastructure, meaning you can also dive into the entire codebase if you want to. Be sure to check out some of the functionality that is already there and try to understand what it does and how it works.

# Other functionality
## Translation
In order for every one of our members to be able to use the app, we provide translations for the app. To accommodate this, we use `react-i18next`, which can be used as follows:

```javascript
import { translate } from 'react-i18next';

const ExampleScreen = (props) => {
  const { t } = props;
  return <Text>{t('This is an example screen.')}</Text>;
}

export default translate('screens/example/ExampleScreen')(ExampleScreen);
```

The `translate` function returns a higher order component with an extra prop: `t`. This `t` prop is the translation function that can be used to provide the actual translations. The string we pass to this translation function is the English text we want to display.

Then, to translate this string, we use the command `yarn locales:collect`. This finds all occurrences of the translate function, their respective namespaces, adds these namespaces to `app/assets/locales/index.js` and creates a locale file for each namespace. If we assume the example above is located at `app/ui/screens/example/ExampleScreen.js`, this file would be called `app/assets/locales/nl/app/ui/screens/example/ExampleScreen.json`. The locale file contains a JSON object with all translations. If we take the example above again, we would have the following:

```json
{
  "This is an example screen.": "Dit is een voorbeeldscherm."
}
```


That's all! Implement the translation function in the correct component, run `yarn locales:collect` and fill in the correct translations for each of the newly generated locale strings, and your bilingual app is ready to go!

## Navigation
For the navigation within the app, we no longer use the standard method of actions, sagas and reducers. Instead, we use `react-navigation` with some additional wrappers. Consequently, we only have to describe our app's routes in `app/navigation.js`, add some additional actions and add some lines to the navigation saga. Let's dive into it.

In `app/navigation.js`, we define the structure of all screens within our app. It contains three navigators:

```javascript
const MainNavigator = createDrawerNavigator({
  Welcome,
  Calendar,
  MemberList,
  Settings,
}, {
  contentComponent: Sidebar,
});

const SignedInNavigator = createStackNavigator({
  MainNavigator,
  Event,
  Profile,
  Pizza,
  Registration,
}, {
  headerMode: 'none',
});

const AppNavigator = createSwitchNavigator({
  Splash: SplashScreen,
  Auth: Login,
  SignedIn: SignedInNavigator,
});
```

The `MainNavigator` contains all screens we can reach by using the sidebar. So to speak, it contains the different sections of our app.  
Then, as a wrapper around that, we have the `SignedInNavigator` which is displayed whenever the user is logged in. It contains the `MainNavigator` and all other screens we have inside the app. Consequently, if we want to add a new screen but not necessarily a new section, this is where we have to add it.  
Finally, as the top-level wrapper, we have the `AppNavigator`, which contains the `SignedInNavigator`, the `Login` screen and a `SplashScreen` as an intermediate screen. This is where we make the distinction between whether the user is logged in, logging in or logged out.

Furthermore, we also define the three actions we want to perform concerning the navigation: `navigate`, `goBack` and `toggleDrawer`.  
In the `navigation` saga, we provide sagas that call the actions described above. Finally, to actually perform one of these actions, we simply catch an action in the `navigation` saga and forward it to the corresponding saga, like this:

```javascript
function* routerSaga() {
  yield takeEvery(navigationActions.BACK, back);
  yield takeEvery(navigationActions.TOGGLE_DRAWER, toggleDrawer);
  yield takeEvery(welcomeActions.OPEN, navigate, 'Welcome');
  yield takeEvery(settingsActions.OPEN, navigate, 'Settings');
  // And more
}
```

As you can see, we define an action for each of the navigation actions we want to perform. Instead of defining all actions in one `navigation` file, we put them alongside the other actions for a specific module. For example, we define an action `open` in the Welcome actions, and whenever this action is dispatched we navigate to the Welcome screen.

So, in order to add a new screen and allow the user to navigate to it, we have to do the following:

* Add the screen to one of the three navigators in `app/navigation.js`.
* Add an action for opening the screen.
* Catch the action in the navigation saga and forward it to the correct function.

# Final notes
Hopefully you now understand the basics of the app, how everything works together, et cetera. To get started with your own contributions to the app, check out how to make [your first contribution](https://gitlab.science.ru.nl/thalia/ThaliApp/wikis/getting-started/your-first-contribution), or get started on one of our [open issues](https://gitlab.science.ru.nl/thalia/ThaliApp/issues).
