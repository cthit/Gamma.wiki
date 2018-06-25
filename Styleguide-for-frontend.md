Make sure you understand [[Containers]], [[Use-cases]], [[Screens]], [[Views]] and [[Elements]] before continuing to read this style guide. Component is a common name for [[Containers]], [[Use-cases]], [[Screens]], [[Views]] and [[Elements]]. 

# File names
* Every file, except `index.js`, should have the `.jsx` file extension. 

* Files, except `index.js`, should be in PascalCase and folder should be in kebab-case.

* To show that a Component is a view, name it `Component.view.jsx`. E.g. `Search.view.jsx`. This applies to [[Screens]], [[Views]], [[Elements]] and [[Containers]]. If you want to add a styles file, then add it as another extension. Same goes for [[Containers]]. E.g. `Search.view.styles.jsx` and `Search.view.container.jsx`.

* [[Use-cases]], [[Screens]], [[Views]], [[Elements]] and [[Containers]] shouldn't have their respective name as a suffix in the name. E.g. don't name it `ShowUsersScreen.jsx`. Name it `ShowUsers.screen.jsx`

*  An [[element|Elements]] to a [[view|Views]] should have the name of the [[view|Views]] as a prefix. For example, if the [[view|Views]] `Restaurant` has an [[element|Elements]] which represents the title, the name of that [[element|Elements]] should be `RestaurantTitle`. This so it can't be mistaken as a common title by other components. 

# File structure

## Example

### Folders only

```
├── common
│   ├── elements
│   │   └── button
│   └── views
│       └── navigation
│           └── elements
│               └── navigation-item
├── common-ui
│   ├── layout
│   └── text
└── use-cases
    └── users
        ├── common-views
        │   └── user
        │       └── elements
        │           └── user-image
        └── screens
            ├── show-users
            │   └── views
            │       └── search
            │           └── elements
            │               └── search-field
            └── user-details

```

### Full file structure example

```
├── common
│   ├── elements
│   │   └── button
│   │       ├── Button.element.jsx
│   │       ├── Button.element.styles.jsx
│   │       └── index.js
│   └── views
│       └── navigation
│           ├── elements
│           │   └── navigation-item
│           │       ├── index.js
│           │       ├── NavigationItem.element.container.jsx
│           │       ├── NavigationItem.element.jsx
│           │       └── NavigationItem.element.styles.jsx
│           ├── index.js
│           ├── Navigation.view.jsx
│           └── Navigation.view.styles.jsx
├── common-ui
│   ├── layout
│   │   ├── index.js
│   │   └── Layout.styles.jsx
│   └── text
│       ├── index.js
│       └── Text.styles.jsx
└── use-cases
    └── users
        ├── common-views
        │   └── user
        │       ├── elements
        │       │   └── user-image
        │       │       ├── index.js
        │       │       ├── UserImage.element.container.jsx
        │       │       ├── UserImage.element.jsx
        │       │       └── UserImage.element.styles.jsx
        │       ├── index.js
        │       ├── User.view.container.jsx
        │       ├── User.view.jsx
        │       └── User.view.styles.jsx
        ├── index.js
        ├── screens
        │   ├── show-users
        │   │   ├── index.js
        │   │   ├── ShowUsers.screen.container.jsx
        │   │   ├── ShowUsers.screen.jsx
        │   │   ├── ShowUsers.screen.styles.jsx
        │   │   └── views
        │   │       └── search
        │   │           ├── elements
        │   │           │   └── search-field
        │   │           │       ├── index.js
        │   │           │       ├── SearchField.element.jsx
        │   │           │       └── SearchField.element.styles.jsx
        │   │           ├── index.js
        │   │           ├── Search.view.container.jsx
        │   │           ├── Search.view.jsx
        │   │           └── Search.view.styles.jsx
        │   └── user-details
        │       ├── index.js
        │       ├── UserDetails.screen.container.jsx
        │       ├── UserDetails.screen.jsx
        │       └── UserDetails.screen.styles.jsx
        ├── Users.action-creator.jsx
        ├── Users.actions.jsx
        ├── Users.jsx
        └── Users.reducer.jsx

```

# `index.js`
`index.js` should point to the [[container|Containers]]. If there isn't a [[container|Containers]], it should point to the main file. E.g. `Search.view.jsx`. If there is however a `Search.view.container.jsx`, index.js should point to that instead. Here's an example on how the "pointing" works: 

```javascript
export {default as Search } from "./Search.view.container.jsx";
```

## Use-cases
A [[use-case|Use-cases]] can be easiest explained with an example. Let us say that `Users` is a [[use-case|Use-cases]]. This [[use-case|Use-cases]] can do two different things, it can either show all the users or it can show one user in detail. These two scenarios are called [[screens|Screens]]. Only one [[screen|Screens]] can be active at a time. 

A [[use-case|Use-cases]] should be a base-url, e.g. "/users" or "/create-account". The next part of the url, e.g. "/users/show" or "/users/portals" is a [[screen|Screens]].  

### Screens

Now these [[screens|Screens]], `ShowUsers` and `UserDetails`, can have multiple [[views|Views]] and [[elements|Elements]]. They can either share them, either within the [[use-case|Use-cases]] folder as [[common-views|Common views]] or from the [[Common]] folder (common/views). If the [[view|Views]] is only applicable from the [[use-case|Use-cases]], they should be inside [[common-view|Common views]]. Same thing applies to [[elements|Elements]]. Each [[screen|Screens]] may of course have their own [[views|Views]] and [[elements|Elements]]. And the [[screens|Screens]] [[views|Views]] may in their turn have an [[elements|Elements]] folder.   

## Common
Now _common_ have either [[Views]], [[Elements]], [[Formatters]] or [[Utils]]. These things should be usable by anything. 

## Common-ui
[[Common-ui]] has two different subfolders, _text_ and _layout_. Styling should be done within the different elements, views etc. 

# Class vs stateless
[[Use-cases]], [[screens|Screens]] and [[views|Views]] can be a class. [[Elements]] may absolutely not be a class. They should always be stateless. 

# Methods

## Getters and setters
* When getting a variable, you should use the `get` prefix. E.g. `getTitle`. 

* When fetching data via http, you should use the `fetch` prefix. E.g. `fetchUserData`. 

* When setting a variable, you should use the `set` prefix. E.g. `setTitle`.

* When sending data to the server, you should use the `send` prefix. E.g. `sendUserData`. 

## Underscore
If a function isn't intended for outside use (outside the file), then the function should have the prefix `_`. E.g. `_privateFunction`. Of course, there isn't such a thing as a private functions in JavaScript, the goal is to signal to developers that you shouldn't use a private function outside the file of which the function lives.  

# Styled components

Styled components must be used instead of css files. 

#Export
Every component should export default. Styles is the exception. 