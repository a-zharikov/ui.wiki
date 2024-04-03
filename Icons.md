Набор иконок от Google [Material Symbols](https://fonts.google.com/icons).

## Вызов иконки в элементе 
Через класс `icon` и названием иконки взятом с сайта **Material Symbols**
```html
<i class="icon">search</i>
```

## Вызов иконки в mixin
```scss
.element {
  @include icon($zui-24,$primary);
}
```

`$zui-24` - размер иконки  
`$primary` - цвет иконки