# RepeatButton

## Призначення

`RepeatButton` повторно генерує `Click`, поки користувач утримує кнопку. Це підходить для дій на зразок покрокового збільшення значення.

## Властивості

| Властивість | Призначення |
| --- | --- |
| `Delay` | Затримка перед початком повторення, у мілісекундах. |
| `Interval` | Інтервал між повтореннями, у мілісекундах. |

## Приклад

```xml
<StackPanel>
    <TextBlock x:Name="CountText" Text="0" />
    <RepeatButton Content="+1" Delay="500" Interval="150"
                  Click="IncreaseButton_Click" />
</StackPanel>
```

Додайте поле й обробник усередину класу `MainWindow`.

```csharp
private int count;

private void IncreaseButton_Click(object sender, RoutedEventArgs e)
{
    count++;
    CountText.Text = count.ToString();
}
```

Коротке натискання збільшує число на одиницю. Під час утримання число продовжує зростати; після відпускання повторення припиняється.

![Лічильник із числом 4 над кнопкою +1](../../images/wpf/controls/repeatbutton.png)

Стан лічильника після чотирьох подій `Click`.
