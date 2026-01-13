# Position in CSS

## What is position property?
- The position property in CSS determines how an element is positioned in the document. It works with top, right, bottom and left properties.

## Valid position values:
- static (default)
- relative
- absolute
- fixed
- sticky

## 1. static (default):
- This is default position.
- Elements are positioned based on the normal flow of the document.
- There is no effect of top, right, bottom, and left.
```
<div style="position: static; top: 10px;">
  This won't move
</div>
```
- Nothing happens, because static ignores top and other position properties.

## 2. relative:
- Elements positioned relative to its original position.
- It still occupies its original space in layout.
- top, right, bottom, left move the element from its original position, but the space it would occupy remains same.
```
<div style="position: relative; top: 20px; left: 30px;">
  I moved down 20px and right 30px from my original position.
</div>
```

## 3. absolute:
- The element is removed from the normal document flow (no space is reserved for it).
- It's positioned relative to the nearest positioned ancestor (ancestor with `position: relative`, `absolute`, or `fixed`).
- If no such ancestor exists, it's positioned relative to the `<html>` (viewport).
```
<div style="position: relative;">
  <div style="position: absolute; top: 10px; left: 10px;">
    I’m absolutely positioned 10px from my parent.
  </div>
</div>
```
- If parent doesn't have position: relative, the child positions relative to the body or document root.

## 4. fixed
- The element is removed from the document (like `absolute`).
- It's positioned relative to viewport.
- It's doesn't moved when page is scrolled.
```
<div style="position: fixed; top: 0; right: 0;">
  I’m always at the top-right, even when scrolling!
</div>
```
- Use cases: Sticky Headers, Floating buttons, Always visible nevigation menus

## 5. sticky
- Hybrid of relative and fixed.
- The element acts like relative untill it hits a defined offset (like `top: 0`).
- Then its sticks like fixed within its container you scroll.
```
<div style="position: sticky; top: 0; background: yellow;">
  I stick to the top when you scroll.
</div>
```
### Notes for sticky:
- Its works only inside a scrollable container.
- Container must have a height or overflow for sticky to trigger.