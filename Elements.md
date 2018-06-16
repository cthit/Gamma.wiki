## Definition
Element, which also can be called a presentational component, is a dumb component who only displays the data which it gets from props. It can only call functions provided in props, but it should never define their own functions. Elements should always be stateless. An element should never contain another element. 

## Example of an element

```javascript
import React from "react";
import styled from "styled-components";
import { Text } from "../../common-ui/text";

export const Footer = () => (
  <FooterContainer>
    <Text>Think with Portals ❤</Text>
  </FooterContainer>
);

const FooterContainer = styled.div`
  text-align: center;
`;
```

```javascript
export const Footer = () => (); 
```
is actually a function, but thanks to ES2015 arrow functions and ReactJS 14, we can write the above syntax. The first () is the parameters, and the second what to return. 

Note how we define specific css code inside the element instead of a seperate styles.js file which often used by [[Use-cases]], [[Screens]] and [[Views]]. Of course we can still used styling from the [[Common-ui]] as normally. Though if we have another element that needs to have it's text-aligned center (which is very probable), you should define it in [[Common-ui]] instead.

Elements should use the .jsx filetype instead of .js. This should be an indicator that the file in question is an element. 