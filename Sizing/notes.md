# What Are %, em, and rem?

They are relative length units in CSS used for sizing elements, fonts, paddings, margins, and more.

| Unit  | Description                                             | Relative To                 |
| ----- | ------------------------------------------------------- | --------------------------- |
| `%`   | Percentage of the **parent element** size               | Parent element's dimensions |
| `em`  | Relative to the **font size of the current element**    | Current element's font size |
| `rem` | Relative to the **root element's font size (`<html>`)** | Root font size              |


## Understand each units in detail:

### 1. % (Percentage)
- Represents a fraction of the parent element's size.
- Commonly used for width, height, margin, padding, and responsive layouts.

### 2. em (Relative to the Current Element)
- Relative to the font size of the current element or its parent if not explicitly set.
- Typically used for font sizes, spacing, and responsive typography.

### 3. rem (Root Em)
- Always relative to the root element's font size (`<html>`).
- Typically used for global font scaling and consistent spacing.
