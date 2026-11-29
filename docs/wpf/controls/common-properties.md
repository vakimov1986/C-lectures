# Спільні властивості

## Ім’я елемента

Директива `x:Name` дає елементу ім’я, за яким до нього можна звертатися в XAML і в коді вікна. Модифікатор згенерованого поля можна вказати явно за допомогою `x:FieldModifier`. Ця директива застосовується до іменованого елемента в розмітці з `x:Class` на кореневому елементі.

```xml
<Button x:Name="SaveButton" x:FieldModifier="private" Content="Зберегти" />
```

Докладніше про зв’язок іменованих елементів із кодом див. у темі [«XAML і C#»](../introduction/code-behind.md).

## Видимість

| Значення `Visibility` | Поведінка |
| --- | --- |
| `Visible` | Елемент видно, і він займає місце. |
| `Hidden` | Елемент прихований, але місце для нього зберігається. |
| `Collapsed` | Елемент прихований, місце для нього не виділяється. |

```xml
<StackPanel>
    <Button Visibility="Hidden" Content="Прихована кнопка" />
    <Button Visibility="Collapsed" Content="Згорнута кнопка" />
    <Button Content="Видима кнопка" />
</StackPanel>
```

Перед видимою кнопкою залишається місце лише від елемента зі значенням `Hidden`.

## Шрифт і колір

`FontFamily` задає сімейство шрифту, `FontSize` — розмір, `FontStyle` — накреслення, `FontWeight` — насиченість, `FontStretch` — ширину накреслення.

`Background` задає пензель для фону, а `Foreground` — для тексту. Для суцільного кольору в XAML можна вказати назву кольору, значення `#RRGGBB` або `#AARRGGBB` із каналом прозорості.

```xml
<Button Content="Зберегти"
        FontSize="16" FontWeight="Bold"
        Background="LightGray" Foreground="#8B0000" />
```

У C# суцільний пензель можна створити через `new SolidColorBrush(Colors.DarkRed)`. Типи `SolidColorBrush` і `Colors` належать до простору імен `System.Windows.Media`.

## Курсор і напрямок

`Cursor` задає вказівник миші над елементом, наприклад `Hand`, `Arrow` або `Wait`. `FlowDirection` задає напрямок потоку вмісту: `LeftToRight` або `RightToLeft`.
