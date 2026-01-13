# Flex Box

## What is Flexbox?
- Flexbox is one dimentional layout system in CSS use to arrange items in row or columns. It easily aligns, justify, and distribute space among items inside a container, even when their size is dynamic.

## Basic Concept:
To use flexbox:
1. Set a container's `display` as `flex` or `inline-flex`.
2. Child elements (called `flex items`) will then respond to Flexbox rules.
```
.container {
  display: flex;
}
```

## Two Axes in Flexbox
- Main Axis: (default: Horizontal)
- Cross Axis: (perpendicular to main axis)
- flex-direction controls the main axis direction.

## Parent Container Properties:

### 1. display: flex or inline-flex
- flex: Makes the element a block-level flex container.
- flex-inline: makes it inline-level.

### 2. flex-direction
Defines the main axis direction:
```
.container {
  display: flex;
  flex-direction: row | row-reverse | column | column-reverse;
}
```
- row: Direction `Left → Right`, Main Axis `Horizontal`, Cross Axis `Vertical`
- column: Direction `Top → Bottom`, Main Axis `Vertical`, Cross Axis `Horizontal`

### 3. justify-content:
Aligns items along the main axis (left ↔ right or top ↕ bottom depending on direction)
```
.container {
  justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly;
}
```

| Value           | Description                           |
| --------------- | ------------------------------------- |
| `flex-start`    | Start of main axis                    |
| `flex-end`      | End of main axis                      |
| `center`        | Center along main axis                |
| `space-between` | Equal space between (no outer margin) |
| `space-around`  | Equal space around                    |
| `space-evenly`  | Equal space between *and* around      |

### 4. align-items
```
.container {
  align-items: stretch | flex-start | flex-end | center | baseline;
}
```

| Value        | Description                              |
| ------------ | ---------------------------------------- |
| `stretch`    | Default. Items stretch to container size |
| `flex-start` | Align items at the start of cross axis   |
| `center`     | Align items in the center (vertically)   |
| `baseline`   | Align items along their text baseline    |


### 5. flex-wrap
- Controls the items wrap to the next line.
```
.container {
  flex-wrap: nowrap | wrap | wrap-reverse;
}
```

### 6 gap:
- Space between flex items.
```
.container {
  gap: 20px;
}
```
- Why we should use? => Better than using margin.

