Redux containers. Maps dispatches to props as functions and maps data from the redux store to props as values. These two maps are then mapped to either a view or an element. See example from [here](https://github.com/reduxjs/redux/blob/master/examples/todos/src/containers/FilterLink.js): 

```javascript
import { connect } from 'react-redux'
import { toggleTodo } from '../actions'
import TodoList from '../components/TodoList'
import { VisibilityFilters } from '../actions'

const getVisibleTodos = (todos, filter) => {
  switch (filter) {
    case VisibilityFilters.SHOW_ALL:
      return todos
    case VisibilityFilters.SHOW_COMPLETED:
      return todos.filter(t => t.completed)
    case VisibilityFilters.SHOW_ACTIVE:
      return todos.filter(t => !t.completed)
    default:
      throw new Error('Unknown filter: ' + filter)
  }
}

const mapStateToProps = state => ({
  todos: getVisibleTodos(state.todos, state.visibilityFilter)
})

const mapDispatchToProps = dispatch => ({
  toggleTodo: id => dispatch(toggleTodo(id))
})

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(TodoList)
```

Containers should also be responsible to make sure as often as it can, that the data sent downwards is correctly formatted. This is especially important if the container maps the data to an element, the element isn't allowed any functions or formatting. 
