# TileMode

## Режими повторення

`TileMode` визначає, як `ImageBrush`, `DrawingBrush` або `VisualBrush` повторює базову плитку. Щоб повторення було видно, задайте через `Viewport` розмір плитки менший за область заповнення.

| Значення | Результат |
| --- | --- |
| `None` | Малюється одна плитка. Решта області залишається прозорою. |
| `Tile` | Усі плитки повторюються без віддзеркалення. |
| `FlipX` | Плитки в сусідніх стовпцях віддзеркалюються по горизонталі. |
| `FlipY` | Плитки в сусідніх рядках віддзеркалюються по вертикалі. |
| `FlipXY` | Поєднує обидва напрямки віддзеркалення. |

## Приклад

```xml
<Rectangle Width="100" Height="100" Stroke="LightGray">
    <Rectangle.Fill>
        <DrawingBrush Viewport="0,0,0.25,0.25" TileMode="FlipXY">
            <DrawingBrush.Drawing>
                <GeometryDrawing Brush="LightSteelBlue"
                                 Geometry="M 0,0 L 24,0 0,24 Z">
                    <GeometryDrawing.Pen><Pen Brush="MidnightBlue" /></GeometryDrawing.Pen>
                </GeometryDrawing>
            </DrawingBrush.Drawing>
        </DrawingBrush>
    </Rectangle.Fill>
</Rectangle>
```

**Результат виконання.** Той самий трикутник утворює п’ять різних візерунків залежно від значення `TileMode`.

![П’ять результатів для одного трикутника: FlipX, FlipXY, FlipY, None і Tile](../../images/wpf/brushes/tile-modes.png){ .brush-result width="660" }

У прикладі `Viewport` задано відносно області заповнення. Якщо встановити `ViewportUnits="Absolute"`, координати та розміри плитки задаватимуться в локальних одиницях WPF.

[Докладніше про режими повторення у Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/graphics-multimedia/how-to-create-different-tile-patterns-with-a-tilebrush)
