# Эскиз компоновки. Транспортный ярус

Дата: 21.12.2026  
Статус: схема по `TZ.md`. Не утверждено: диаметр колеса, ход каретки АКБ, приводы.  
Габарит в плане 50×50 см — утверждён.  
Картинка: открыть `sketch.html`.

## Вид сверху

Перед — верх схемы. Шесть одинаковых модулей: левый и правый борт, оси передняя / средняя / задняя.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 560" width="520" height="560" role="img" aria-label="Вид сверху: платформа 50 на 50 см, шесть модулей, каретка АКБ, IMU">
  <rect x="60" y="40" width="400" height="400" fill="#f4f1ea" stroke="#222" stroke-width="3"/>
  <text x="260" y="28" text-anchor="middle" font-family="sans-serif" font-size="16">50 см</text>
  <text x="28" y="240" text-anchor="middle" font-family="sans-serif" font-size="16" transform="rotate(-90 28 240)">50 см</text>
  <text x="260" y="62" text-anchor="middle" font-family="sans-serif" font-size="14">перёд</text>

  <!-- modules: circle = steer axis, rect = wheel -->
  <g fill="#d9e4f2" stroke="#1a365d" stroke-width="2">
    <circle cx="120" cy="110" r="28"/>
    <rect x="108" y="88" width="24" height="44" rx="4"/>
    <circle cx="120" cy="240" r="28"/>
    <rect x="108" y="218" width="24" height="44" rx="4"/>
    <circle cx="120" cy="370" r="28"/>
    <rect x="108" y="348" width="24" height="44" rx="4"/>
    <circle cx="400" cy="110" r="28"/>
    <rect x="388" y="88" width="24" height="44" rx="4"/>
    <circle cx="400" cy="240" r="28"/>
    <rect x="388" y="218" width="24" height="44" rx="4"/>
    <circle cx="400" cy="370" r="28"/>
    <rect x="388" y="348" width="24" height="44" rx="4"/>
  </g>
  <g font-family="sans-serif" font-size="12" fill="#1a365d">
    <text x="120" y="150" text-anchor="middle">ПЛ</text>
    <text x="120" y="280" text-anchor="middle">СЛ</text>
    <text x="120" y="410" text-anchor="middle">ЗЛ</text>
    <text x="400" y="150" text-anchor="middle">ПП</text>
    <text x="400" y="280" text-anchor="middle">СП</text>
    <text x="400" y="410" text-anchor="middle">ЗП</text>
  </g>

  <!-- battery carriage travel zone -->
  <rect x="175" y="155" width="170" height="170" fill="none" stroke="#666" stroke-dasharray="6 4" stroke-width="2"/>
  <rect x="210" y="190" width="100" height="100" fill="#f6e2b3" stroke="#8a5a00" stroke-width="2"/>
  <text x="260" y="245" text-anchor="middle" font-family="sans-serif" font-size="14">АКБ</text>
  <text x="260" y="262" text-anchor="middle" font-family="sans-serif" font-size="11">каретка X–Y</text>

  <!-- IMU -->
  <circle cx="260" cy="175" r="8" fill="#b91c1c"/>
  <text x="276" y="179" font-family="sans-serif" font-size="12">IMU</text>

  <text x="260" y="470" text-anchor="middle" font-family="sans-serif" font-size="13">Пунктир — зона хода каретки, величина хода не утверждена</text>
  <text x="260" y="492" text-anchor="middle" font-family="sans-serif" font-size="13">Круг модуля — поворот колеса ±90°</text>
  <text x="260" y="514" text-anchor="middle" font-family="sans-serif" font-size="13">Формула 6×6: ПЛ ПП / СЛ СП / ЗЛ ЗП</text>
</svg>
```

## Вид сбоку

Кузов горизонтален. Колесо поднимается на +25 см. Ниже номинала ход не задан.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 280" width="560" height="280" role="img" aria-label="Вид сбоку: горизонтальный кузов, три колеса борта, подъём колеса 25 см">
  <rect x="70" y="70" width="400" height="36" fill="#f4f1ea" stroke="#222" stroke-width="3"/>
  <text x="270" y="58" text-anchor="middle" font-family="sans-serif" font-size="14">несущая платформа, горизонт</text>
  <rect x="230" y="78" width="80" height="20" fill="#f6e2b3" stroke="#8a5a00" stroke-width="2"/>
  <text x="270" y="93" text-anchor="middle" font-family="sans-serif" font-size="11">АКБ</text>

  <line x1="40" y1="230" x2="520" y2="230" stroke="#444" stroke-width="2"/>
  <text x="500" y="248" font-family="sans-serif" font-size="12">пол</text>

  <!-- three side wheels nominal -->
  <g fill="#d9e4f2" stroke="#1a365d" stroke-width="2">
    <rect x="108" y="106" width="16" height="70"/>
    <circle cx="116" cy="196" r="34"/>
    <rect x="262" y="106" width="16" height="70"/>
    <circle cx="270" cy="196" r="34"/>
    <rect x="416" y="106" width="16" height="70"/>
    <circle cx="424" cy="196" r="34"/>
  </g>
  <text x="116" y="200" text-anchor="middle" font-family="sans-serif" font-size="11">П</text>
  <text x="270" y="200" text-anchor="middle" font-family="sans-serif" font-size="11">С</text>
  <text x="424" y="200" text-anchor="middle" font-family="sans-serif" font-size="11">З</text>

  <!-- lift arrow -->
  <line x1="500" y1="196" x2="500" y2="120" stroke="#b91c1c" stroke-width="2"/>
  <polygon points="500,112 494,124 506,124" fill="#b91c1c"/>
  <text x="508" y="160" font-family="sans-serif" font-size="12" fill="#b91c1c">+25 см</text>
  <text x="270" y="268" text-anchor="middle" font-family="sans-serif" font-size="12">Диаметр колеса на эскизе условный, не утверждён</text>
</svg>
```

## Состав яруса

| Узел | Место | Статус |
|---|---|---|
| Несущая платформа 50×50 см | основа яруса | утверждено |
| 6 модулей 6×6 | два борта, три оси | утверждено |
| Каретка АКБ X–Y | центр платформы | утверждено место как рабочая схема |
| IMU | транспортный ярус | утверждено |
| Приводы модулей | в модуле | тип не утверждён |

## Лестница на схеме

- Подъём: оба передних модуля поднимают колёса, средние и задние держат опору, кузов горизонтален, АКБ едет по каретке.
- Спуск: опустить всю платформу, затем опустить передние колёса.
