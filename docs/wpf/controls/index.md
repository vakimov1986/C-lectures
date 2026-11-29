# Елементи керування

Елементи керування дають змогу вводити дані, вибирати варіанти й запускати дії. [Контейнери компонування](../layout/index.md) визначають, де ці елементи розташуються у вікні.

## З чого складається форма

```xml
<StackPanel Margin="16">
    <Label Target="{Binding ElementName=NameBox}">_Ім’я</Label>
    <TextBox x:Name="NameBox" MaxLength="60" />
    <Button Margin="0,8,0,0" Content="Підтвердити" />
</StackPanel>
```

Мітка пояснює, що вводити, текстове поле приймає введення, а кнопка позначає дію. Щоб виконати дію після натискання, під’єднайте [обробник події Click](button.md).

## Вибір елемента

| Потреба | Елемент |
| --- | --- |
| Показати або відредагувати текст | [TextBlock](textblock.md), [TextBox](textbox.md) |
| Підписати поле або ввести пароль | [Label](label.md), [PasswordBox](passwordbox.md) |
| Запустити дію один раз або повторювати її під час утримання | [Button](button.md), [RepeatButton](repeatbutton.md) |
| Змінити стан або вибрати варіант | [ToggleButton](togglebutton.md), [CheckBox](checkbox.md), [RadioButton](radiobutton.md) |
| Згрупувати пов’язані елементи | [GroupBox](groupbox.md), [Expander](expander.md) |

У WPF є й інші сімейства: списки (`ListBox`, `ComboBox`), елементи зі шкалою значень (`Slider`, `ProgressBar`) та елементи для вибору дати (`DatePicker`, `Calendar`).
