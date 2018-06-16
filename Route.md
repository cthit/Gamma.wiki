## What is Route?
Used to define the url path for only one use-case. Route comes from [[React-router-dom]].

## Usage
Route is only used in App.js. 

```html				
<Route path="/" exact>
  <Home/>
</Route>
```
A simple routing for /. Exact tells the router that only if the path is exactly / should Home be rendered.  

```html
<Route
  path="/users/:id"
  exact
  render={props => <User {...props} />}/> 
```
This time we send the User the id prop. 



