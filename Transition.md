## Transition
`@include transition` - плавно изменяет `css` свойства.  
#### SCSS
```scss
.block {
  @include transition;
}
```
#### CSS
```css
.block {
  transition: all 500ms ease-in-out;
}
```
#### SCSS
```scss
.block {
  @include transition(250);
}
```
#### CSS
```css
.block {
  transition: all 250ms ease-in-out;
}
```

## Delay
`@include transition-delay` - плавно изменяет `css` свойства с задержкой.  
#### SCSS
```scss
.block {
  @include transition-delay(500,250);
}
```
#### CSS
```css
.block {
  transition: all 500ms ease-in-out;
  transition-delay: 250ms;
}