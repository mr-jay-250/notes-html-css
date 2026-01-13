# Media Query

- It uses the `@media` rule to include a block of CSS property only if a ceetain condition true.

### Example:
- If browser window is 540px or smaller, in this case if we want background color is red:
```
.container {
    background-color: blue;
}

h4, h6 {
    font-size: 18px;
}

@media only screen and (max_width: 1040px) {
    .container {
        display: flex;
        font-size: 16px;
        color: white;
        flex-direction: space-between;
        background-color: green;
    }

    h4, h6 {
        font-size: 14px;
    }
}

@media only screen and (max_width: 540px) {
    .container {
        flex-direction: center;
        background-color: red;
    }

    h4, h6 {
        font-size: 12px;
    }
}
```