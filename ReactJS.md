## What is ReactJS
ReactJS is a library for building websites. More info about it can be read here: https://reactjs.org/

## Project Structure
The project is structured into three main folders. Use-cases, common and common-ui. 

### Use-cases
A use-case is for example Login, Home or Settings. Gamma switches between these use-cases throughout the website. There's never more than one active use-case. It may contain multiple containers, views and elements in a logical manner.

### Common
Contains elements, views etc that is used by more than one use-case. Instead of copying code from one use-case to another, put the desired code in common and let the two use-cases use the same code. 

### Common-ui
Has a lot of commonly used [[styled-components]]. If something is used in two places or more, it should be placed here. 

### Subfolders used in Use-cases and Common
These folders can be seen in use-cases and common. If a view for example is used by two or more use-cases, then it should be moved to common.  

#### Containers
Redux containers. Maps dispatches to props as functions and maps data from the redux store to props as values. These two maps are then mapped to either a view or an element. See example from [here](https://github.com/reduxjs/redux/blob/master/examples/todos/src/containers/FilterLink.js): 

```javascript
const mapStateToProps = (state, ownProps) => ({
  active: ownProps.filter === state.visibilityFilter
})

const mapDispatchToProps = (dispatch, ownProps) => ({
  onClick: () => dispatch(setVisibilityFilter(ownProps.filter))
})

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(Link)
```

Containers should also be responsible to make sure as often as it can, that the data sent downwards is correctly formatted. This is especially important if the container maps the data to an element, the element isn't allowed any functions or formatting. 

#### Elements
Element, which also can be called a presentational component, is a dumb component who only displays the data which it gets from props. It can only call functions provided in props, but it should never define their own functions. Elements should always be stateless. An element should never contain another element. 

#### Views
A view may contain other views, as opposed to element. A view can also contain multiple elements. A view may have a state and functions, but either of this should rarely be used. If you need for example a formatter, make the container format the text instead. 

#### Actions
Action are payloads of information that send data from your application to your store. This is the only source of information for the store. Actions and actions creator, the way actions actually gets created and dispatched, may be structure in any way shape or form. Actions can be seen in both use-cases and common, but work should be done to separate actions as much as possible into use-cases. Actions should also have a prefix. In the use-case create-account, the prefix CREATE_ACCOUNT is used for every action .

#### Reducers
Reducers specify how the applications's state changes in response to actions sent to the store. Reducers should only be used in use-cases, since reducers explain the data used in a use-case. A reducer for a use-case may be split into multiple files, but there should always be a reducer containing all reducers in a index.js file inside the reducers folder. 



