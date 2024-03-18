## Дефолтное
Значение, если не указывать цвет, то применится цвет по умолчанию.
#### SCSS
```scss
.block {
  @include text($normal-x5);
}
```
#### CSS
```css
.block {
  color: #202327;
  font: 400 20px/28px "Montserrat", sans-serif;
}
```
## Кастомный цвет
#### SCSS
```scss
.block {
  @include text($normal-x5,$caption);
}
```
#### CSS
```css
.block {
  color: #788394;
  font: 400 20px/28px "Montserrat", sans-serif;
}
```