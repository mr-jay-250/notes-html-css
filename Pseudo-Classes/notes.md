# What Are Pseudo-Classes?

- Pseudo-Classes are the keywords added to selectors that specifies a special state of the selected elements. They are denoted with colon(`:`) followed by the pseudo-class name.

## Syntax:
```
selector:pseudo-class {
  property: value;
}
```

## Why Use Pseudo-Classes?
- Style elements based on user interaction (e.g., `:hover`, `:focus`)
- Target structural elements (e.g., `:first-child`, `:nth-child`)
- Style elements based on input validity (e.g., `:valid`, `:invalid`)
- Select special states (e.g., `:checked`, `:disabled`)

## Types of Pseudo-Classes:
1. User Action Pseudo-Classes
2. Structural Pseudo-Classes
3. Form State Pseudo-Classes
4. Negation Pseudo-Class
5. Other Special Pseudo-Classes


### 1. User Action Pseudo-Classes
These Pseudo-Classes change the style based on user interaction.
- `:hover` => Applied when the user hovers over an element
- `:active` => Applied when an element is being clicked
- `:focus` => Applied when an element (like a form field) is in focused
- `:visited` => Applied to visited links
- `:link` => Applied to unvisited links

### 2. Structural Pseudo-Classes
These pseudo-classes help in selecting elements based on their position within a parent.
- `:first-child` => Selects the first child element
- `:last-child` => Selects the last child element
- `:nth-child(n)` => Selects the nth child (1-based indexing)
- `:nth-of-type(n)` => Selects the nth element of a specific type
- `:only-child` => Selects an element that is the only child
- `:empty` => Selects elements that have no children

### 3. Form State Pseudo-Classes
These pseudo-classes are used to style form elements based on their state.
- `:enabled` => Selects enabled form elements
- `:disabled` => Selects disabled form elements
- `:checked` => Selects checked checkboxes or radio buttons
- `:valid` => Selects valid input elements
- `:invalid` => Selects invalid input elements
- `:required` => Selects required input fields
- `:optional` => Selects optional input fields

### 4. Negation Pseudo-Class
`:not(selector)` => Exclude elements that do not match the selector

### 5. Other Special Pseudo-Classes
- `:root` => Selects the root element (typically `<html>`)
- `:target` => Selects an element with a matching fragment identifier
- `:nth-of-type(n)` => Selects the nth element of a specific type