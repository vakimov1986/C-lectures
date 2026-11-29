# Режими та момент оновлення

## Напрямок передачі даних

| `Mode` | Як передається значення |
| --- | --- |
| `OneWay` | Від джерела до приймача. |
| `TwoWay` | В обох напрямках. |
| `OneWayToSource` | Від приймача до джерела. |
| `OneTime` | Від джерела до приймача при встановленні прив’язки або зміні `DataContext`. |
| `Default` | Режим визначає цільова властивість. Для `TextBox.Text` це `TwoWay`, для багатьох інших властивостей — `OneWay`. |

## Коли оновлюється джерело

`UpdateSourceTrigger` керує моментом передавання змін **від приймача до джерела**.

| Значення | Коли оновлюється джерело |
| --- | --- |
| `PropertyChanged` | Одразу при зміні властивості приймача. |
| `LostFocus` | Коли приймач втрачає фокус. |
| `Explicit` | Після виклику `BindingExpression.UpdateSource()`. |
| `Default` | За правилом цільової властивості. Для `TextBox.Text` це `LostFocus`. |

## Приклад TwoWay

```xml
<StackPanel Margin="12">
    <TextBlock Text="Джерело" />
    <TextBox x:Name="SourceBox" Text="Початковий текст" />
    <TextBlock Text="Приймач" Margin="0,8,0,0" />
    <TextBox x:Name="TargetBox"
             Text="{Binding ElementName=SourceBox, Path=Text,
                            Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
</StackPanel>
```

**Результат виконання.** Введіть «Новий текст» у нижнє поле. Верхнє поле оновиться ще до того, як ви перейдете до іншого елемента. Потім змініть `PropertyChanged` на `LostFocus` і порівняйте поведінку нижнього поля.

![Однаковий новий текст у полях джерела та приймача](../../images/wpf/binding/modes.png){ .brush-result width="420" }
