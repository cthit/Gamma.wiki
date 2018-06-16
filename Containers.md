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
