Sometimes you need to redirect after something has happened. When you can't use NavLink and redirect when the user clicks something, you can redirect manually. It's quite simple, you only have to dispatch an action in redirectActions.js. 

```javascript
import { redirectTo } from "../../../redux/actions/redirectActions";
dispatch(redirectTo("/create-account/input"));
```