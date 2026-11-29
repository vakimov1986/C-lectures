# LinearGradientBrush

## Призначення

`LinearGradientBrush` створює перехід кольорів уздовж прямої. `StartPoint` і `EndPoint` задають напрямок. Кожен `GradientStop` задає колір (`Color`) у певній позиції (`Offset`). Для переходу від початку до кінця використовуйте позиції від `0` до `1`.

За замовчуванням координати відносні до області заповнення. Точка `0,0` відповідає верхньому лівому куту, а `1,1` — нижньому правому.

## Приклад

```xml
<Canvas Width="300" Height="110">
    <Button Content="LinearGradientBrush"
            Canvas.Top="15" Canvas.Right="8" Width="110" Height="30">
        <Button.Background>
            <LinearGradientBrush StartPoint="0.5,1" EndPoint="0.5,0">
                <GradientStop Color="Black" Offset="0" />
                <GradientStop Color="White" Offset="1" />
            </LinearGradientBrush>
        </Button.Background>
        <Button.Foreground>
            <LinearGradientBrush>
                <GradientStop Color="Yellow" Offset="0" />
                <GradientStop Color="Red" Offset="0.5" />
                <GradientStop Color="Blue" Offset="1" />
            </LinearGradientBrush>
        </Button.Foreground>
    </Button>
</Canvas>
```

**Результат виконання.** На кнопці видно чорно-білий градієнт фону та кольоровий градієнт напису.

![Кнопка з чорно-білим фоном і різнокольоровим написом](../../images/wpf/brushes/linear.png){ .brush-result width="420" }

Фон переходить від чорного внизу до білого вгорі. Для напису використано окремий градієнт із трьома кольорами.
