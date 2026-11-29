# DrawingBrush

## Призначення

`DrawingBrush` заповнює область рисунком із властивості `Drawing`. Це може бути `GeometryDrawing` для фігур, `ImageDrawing` для зображення, `VideoDrawing` для відео або `GlyphRunDrawing` для гліфів тексту. `DrawingGroup` об’єднує кілька рисунків в один.

## Приклад із геометрією

```xml
<Rectangle Width="280" Height="200">
    <Rectangle.Fill>
        <DrawingBrush TileMode="FlipXY" Viewport="0,0,0.25,0.25">
            <DrawingBrush.Drawing>
                <DrawingGroup>
                    <GeometryDrawing Brush="Aquamarine">
                        <GeometryDrawing.Pen><Pen Brush="Black" /></GeometryDrawing.Pen>
                        <GeometryDrawing.Geometry>
                            <EllipseGeometry RadiusX="30" RadiusY="30" Center="150,125" />
                        </GeometryDrawing.Geometry>
                    </GeometryDrawing>
                    <GeometryDrawing>
                        <GeometryDrawing.Pen><Pen Brush="Black" /></GeometryDrawing.Pen>
                        <GeometryDrawing.Geometry>
                            <LineGeometry StartPoint="0,0" EndPoint="150,125" />
                        </GeometryDrawing.Geometry>
                    </GeometryDrawing>
                </DrawingGroup>
            </DrawingBrush.Drawing>
        </DrawingBrush>
    </Rectangle.Fill>
</Rectangle>
```

**Результат виконання.** Еліпс і лінія з `DrawingGroup` утворюють візерунок із дзеркальних плиток.

![Повторюваний рисунок із блакитно-зелених еліпсів і діагональних ліній](../../images/wpf/brushes/drawing.png){ .brush-result width="390" }

Одна плитка містить еліпс і лінію. Режим `FlipXY` дзеркально відбиває сусідні плитки.

## Рисунок із зображення

```xml
<Rectangle Width="240" Height="120">
    <Rectangle.Fill>
        <DrawingBrush TileMode="FlipXY" Viewport="0,0,0.25,0.25">
            <DrawingBrush.Drawing>
                <ImageDrawing ImageSource="/Images/brush-sample.png" Rect="0,0,1,1" />
            </DrawingBrush.Drawing>
        </DrawingBrush>
    </Rectangle.Fill>
</Rectangle>
```

**Результат виконання.** `ImageDrawing` дає таку саму сітку плиток, як приклад із [тим самим файлом у ImageBrush](imagebrush.md).

![Дзеркальні плитки з вихідного зображення](../../images/wpf/brushes/drawing-image-tiles.png){ .brush-result width="330" }
