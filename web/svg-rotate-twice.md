# SVG rotate + transform-origin moves the pivot twice

`transform="rotate(30 120 120)"` already turns the shape around the point 120,120. Add this CSS and the pivot is applied a second time, so the shape drifts away:

```css
.needle { transform-origin: 120px 120px; }
```

Use one of the two. I kept the numbers in the attribute and removed the CSS line.
