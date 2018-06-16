## Example
This is an example for styled components where a Button is defined. The example, and more information regarding exactly what styled component is can be found [here](https://www.styled-components.com/).

```javascript
const Button = styled.a`
  display: inline-block;
  border-radius: 3px;
  padding: 0.5rem 0;
  margin: 0.5rem 1rem;
  width: 11rem;
  background: transparent;
  color: white;
  border: 2px solid white;

  ${props => props.primary && css`
    background: white;
    color: palevioletred;
  `}
`
```

This can later be used like so:
```html
<Button>Hi</Button>
```

## How we use styled components
Everything css should be created through styled components. The only exception is index.css. You should never to inline styling or have a css file. A styled component should be as general as possible in the event a styled-component is moved to common-ui. A ground rule is that you should never use a normal html5 tag anywhere in the rendering of a component. 

### Padding, Margin and Spacing
You should never declare padding or margin, it must always be zero (this is set in index.css). The styled components Padding, Margin and Spacing is defined in the layout folder inside common-ui. 

```javascript
export const Margin = styled.div`
  margin: 4px; /*Half the standard margin*/
`;

export const Spacing = styled.div`
  width: 8px;
  height: 8px;
`;

export const Padding = styled.div`
  padding: 8px;
  display: flex;
  flex: 1;
  flex-direction: column;
`;
```
#### Usage: Margin 
```html
<Margin>
  <Header>Gamma</Header>
</Margin>
```
Note that only use-cases and views should use margin. An element shouldn't set it's own margin, they should only care about them self. 

#### Usage: Padding
```html
<Material>
  <Padding>
    <Header> Hello </Header>
  </Padding>
</Material>
```

#### Usage: Spacing
```html
<Text> Some text </Text>
<Spacing/>
<Text> Some more text, with a comfortable distance from the other text element </Text> 
```

