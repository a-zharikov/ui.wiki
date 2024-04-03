`.form` - класс родителя для формы.
```html
<form class="form" action="/">
```

## Инпут с лейблом
```html
<div class="form-row">
  <label for="">Ваше имя</label>
  <input type="search" placeholder="Имя">
  <div class="error-text">Сообщение об ошибки</div>
</div>
```

## Инпут с анимированным лейблом и иконками
```html
<div class="form-input">
  <i class="icon __left">search</i>
  <input type="text" placeholder="Имя" required>
  <label for="">
    Ваше имя
    <div class="error-text">Сообщение об ошибки</div>
  </label>
  <i class="icon __right __hover">close</i>
</div>
```

Данные стили инпутов подходят для:
+ text
+ password
+ email
+ search
+ tel
+ url

## Input number
```html
<div class="form-number">
  <button class="form-number__button" type="button" onclick="this.nextElementSibling.stepDown(); this.nextElementSibling.onchange();">remove</button>
  <input type="number" value="0">
  <button class="form-number__button" type="button" onclick="this.previousElementSibling.stepUp(); this.previousElementSibling.onchange();">add</button>
</div>
```

## Input file
```html
<input type="file">
```