# VisualBrush

## Призначення

`VisualBrush` використовує вигляд візуального елемента WPF як заповнення. Властивість `Visual` може посилатися на наявний елемент або містити окремо визначений елемент.

## Вигляд наявної кнопки

```xml
<Grid Width="280" Height="210" Background="Lavender">
    <Button x:Name="button1" Content="VisualBrush" Background="Black" Foreground="White"
            FontWeight="Black" HorizontalAlignment="Center" VerticalAlignment="Top"
            Width="100" Height="30" />
    <TextBlock HorizontalAlignment="Center" VerticalAlignment="Center" Width="120" Height="35">
        <TextBlock.Background>
            <VisualBrush Visual="{Binding ElementName=button1}" />
        </TextBlock.Background>
    </TextBlock>
    <TextBlock HorizontalAlignment="Center" VerticalAlignment="Bottom" Width="140" Height="50">
        <TextBlock.Background>
            <VisualBrush Visual="{Binding ElementName=button1}" Viewbox="0.1,0.1,0.3,0.7" />
        </TextBlock.Background>
    </TextBlock>
</Grid>
```

**Результат виконання.** Угорі видно кнопку, посередині — її повне зображення, а внизу — збільшений фрагмент.

![Кнопка вгорі, її повний вигляд посередині та збільшений фрагмент унизу](../../images/wpf/brushes/visual.png){ .brush-result width="390" }

Угорі розташовано кнопку. Посередині видно її повний вигляд, а внизу — фрагмент, заданий через `Viewbox`. Натискання на зображення кнопки не викликає подію `Click` самої кнопки.

## Власний візуальний елемент

```xml
<Rectangle Width="240" Height="120">
    <Rectangle.Fill>
        <VisualBrush TileMode="FlipXY" Viewport="0,0,0.25,0.25">
            <VisualBrush.Visual>
                <Rectangle Width="100" Height="100" Fill="Red" />
            </VisualBrush.Visual>
        </VisualBrush>
    </Rectangle.Fill>
</Rectangle>
```

**Результат виконання.** Червоні плитки зливаються в суцільну заливку.

![Прямокутник, заповнений червоним кольором](../../images/wpf/brushes/visual-red.png){ .brush-result width="330" }

Плитки зливаються в суцільну заливку. Щоб побачити, як працює віддзеркалення, потрібен асиметричний рисунок. Такий приклад є на сторінці [TileMode](tilemode.md).
