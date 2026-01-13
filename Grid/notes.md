# Grid

## Defination:
- Grid is a 2-dimentional layout system in CSS that allowes you to create flexible and responsive web designs. It works with both rows and columns simultaneously.

## Key Features:
- Create rows and columns.
- Precisely position elements.
- Control over the spacing and alignment.
- Build complex layouts with minimal code.

## Why Use Grid CSS?
- Unlike Flexbox(one dimentional), Grid handles rows and columns simultaneously.
- Ideal for creating complex and multi-dimentional layouts.
- Offers powerful feature for spacing, alignment, and ordering.

## CSS Grid Basics:

### 1. Setting up a Grid:
```
.container {
  display: grid;
}
```

### 2. Defining rows and columns:
We define rows and columns using:
- `grid-template-column`: Defines the number of columns.
- `grid-template-rows` : Defines the number of rows.
Example:
```
<style>
  .container {
    display: grid;
    grid-template-columns: 100px 200px; /* Two columns: 100px and 200px */
    grid-template-rows: 50px 100px;     /* Two rows: 50px and 100px */
    gap: 10px;                         /* Gap between grid items */
    background-color: lightgray;
  }

  .item {
    background-color: coral;
    color: white;
    padding: 10px;
    text-align: center;
  }
</style>

<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
  <div class="item">4</div>
</div>
```
- Two columns (110px and 200px) and two rows (50px and 100px).
- Grid items automatically flow into the defined space.

## Grid Unit Types
| Unit     | Description                             |
| -------- | --------------------------------------- |
| px       | Fixed size                              |
| %        | Relative to the container’s size        |
| fr       | Fraction of available space             |
| auto     | Adjust size based on content            |
| minmax() | Sets a range between min and max values |
| repeat() | Repeats a pattern of columns/rows       |


### Example of repeat and minmax():
```
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 equal columns */
}
```

- Automatically adjusts between a minimum and maximum value:
```
.container {
  display: grid;
  grid-template-columns: repeat(3, minmax(100px, 1fr)); /* 3 columns */
}
```

## Implicit Rows and Columns:
- If you don't explicitly define enough rows/columns, Grid will automatically create them. You can set a default size using below:
```
.container {
  display: grid;
  grid-auto-rows: 100px;
  grid-auto-columns: 200px;
}
```


## Placing Grid Items

### 1. Basic Positioning
- `grid-row`: Defines the start and end flow.
- `grid-column` : Defines the start and end columns.
```
.item1 {
  grid-row: 1 / 3;      /* Start from row 1, end at row 3 */
  grid-column: 1 / 2;   /* Start from column 1, end at column 2 */
}
```

## Grid Alignment

### Properties:
| Property          | Description                                           | Values                                                                    |
| ----------------- | ----------------------------------------------------- | ------------------------------------------------------------------------- |
| `justify-items`   | Aligns items **horizontally** within their grid cell  | `start`, `end`, `center`, `stretch`                                       |
| `align-items`     | Aligns items **vertically** within their grid cell    | `start`, `end`, `center`, `stretch`                                       |
| `justify-content` | Distributes **space horizontally** between grid items | `start`, `end`, `center`, `space-between`, `space-around`, `space-evenly` |
| `align-content`   | Distributes **space vertically** between grid items   | `start`, `end`, `center`, `space-between`, `space-around`, `space-evenly` |
| `place-items`     | Shorthand for `justify-items` and `align-items`       | `center`, `start`, `end`, `stretch`                                       |
