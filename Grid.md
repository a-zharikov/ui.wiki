#### SCSS
```scss
.block {
  @include grid(repeat(2,1fr),auto,$zui-4);
}
```
#### CSS
```css
.block {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: auto;
  gap: 4px;
}
```