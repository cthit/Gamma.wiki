## What is ReactJS
ReactJS is a library for building websites. More info about it can be read here: https://reactjs.org/

## Project Structure
The project is structured into three main folders. [[Use-cases]], [[Common]] and [[Common-ui]]. 

### Subfolders used in Use-cases and Common
These folders can be seen in use-cases and common. If a view for example is used by two or more use-cases, then it should be moved to common.  

#### Normal ReactJS: 
* [[Containers]]
* [[Views]]
* [[Elements]]
* [[Screens]]

#### Redux specific: 
* [[Reducers]]
* [[Actions]]

### When to use states, and when to use stateless
States should only be used in [[Use-cases]] and [[Views]]. Stateless should be used for [[Elements]]. [[Containers]] have their own [[Redux]] specific declaration. 
