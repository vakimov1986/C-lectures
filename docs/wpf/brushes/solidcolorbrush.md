# SolidColorBrush

## Призначення

`SolidColorBrush` заповнює область одним кольором. `Color` задає колір, а `Opacity` — непрозорість пензля від `0` (прозорий) до `1` (непрозорий).

## Приклад

```xml
<TextBlock x:Name="BrushPreview" Width="160" Height="20"
           TextAlignment="Center" Text="SolidColorBrush">
    <TextBlock.Background>
        <SolidColorBrush Color="Blue" Opacity="0.8" />
    </TextBlock.Background>
    <TextBlock.Foreground>
        <SolidColorBrush Color="White" />
    </TextBlock.Foreground>
</TextBlock>
```

**Результат виконання.** Цей XAML створює `TextBlock` із білим написом «SolidColorBrush» на синьому фоні.

![Білий напис SolidColorBrush на синьому фоні](../../images/wpf/brushes/solid.png){ .brush-result width="280" }

Прозорість застосовано тільки до пензля фону. Білий текст має власний пензель.

## Створення пензля в C\#

Ім’я `BrushPreview`, задане через `x:Name` у прикладі вище, дозволяє звернутися до цього `TextBlock` у коді вікна. Щоб змінити його фон на темно-зелений, додайте цей рядок після виклику `InitializeComponent()` у конструкторі `MainWindow`.

```csharp
BrushPreview.Background = new SolidColorBrush(Colors.DarkGreen);
```

Щоб задати RGB-компоненти кольору `#CFFFFF`, використайте `Color.FromRgb(207, 255, 255)`. Класи пензля й кольору доступні через `using System.Windows.Media;`.
