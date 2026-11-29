# RadialGradientBrush

## Призначення

`RadialGradientBrush` заповнює область градієнтом, який поширюється від початкової точки до межі еліпса.

| Властивість | Призначення |
| --- | --- |
| `GradientOrigin` | Початкова точка переходу кольорів. |
| `Center` | Центр еліпса, що задає межу градієнта. |
| `RadiusX`, `RadiusY` | Горизонтальний і вертикальний радіуси еліпса. |
| `GradientStops` | Кольори й позиції, у яких вони задані. |

## Приклад

```xml
<Rectangle Width="200" Height="100">
    <Rectangle.Fill>
        <RadialGradientBrush GradientOrigin="0.5,0.5" Center="0.5,0.5"
                             RadiusX="0.5" RadiusY="0.5">
            <GradientStop Color="Yellow" Offset="0" />
            <GradientStop Color="Red" Offset="0.25" />
            <GradientStop Color="Blue" Offset="0.75" />
            <GradientStop Color="LimeGreen" Offset="1" />
        </RadialGradientBrush>
    </Rectangle.Fill>
</Rectangle>
```

**Результат виконання.** У прямокутнику колір переходить від жовтого в центрі до зеленого по краях. На ілюстрації позначено позиції кольорів.

![Жовтий, червоний, синій і зелений кольори радіального градієнта з позначеними позиціями](../../images/wpf/brushes/radial.png){ .brush-result width="550" }

На ілюстрації з лекції позначено позиції всіх чотирьох кольорів. У цьому прикладі `GradientOrigin` і `Center` збігаються. Значення `0.5,0.5` задає середину прямокутника. За `MappingMode="Absolute"` координати та радіуси задаються в локальних одиницях WPF.
