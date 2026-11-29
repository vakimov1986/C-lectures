# Прив’язка даних

Прив’язка (`Binding`) пов’язує властивість елемента інтерфейсу з даними. Почнемо з двох елементів у вікні. Текст, який користувач вводить у `TextBox`, одразу з’явиться в `TextBlock`.

## Перший приклад

Замініть вміст вікна на цей `StackPanel`.

```xml
<StackPanel Margin="12">
    <TextBox x:Name="Input" />
    <TextBlock x:Name="Preview" Margin="0,8,0,0"
               Text="{Binding ElementName=Input, Path=Text, Mode=OneWay}" />
</StackPanel>
```

**Результат виконання.** Введіть «Привіт, WPF!» у поле. Той самий текст з’явиться під ним.

![Поле з текстом «Привіт, WPF!» і такий самий напис під ним](../../images/wpf/binding/first.png){ .brush-result width="420" }

| Частина | Що означає в прикладі |
| --- | --- |
| Джерело | Поле з іменем `Input`, задане через `ElementName`. |
| Шлях `Path` | Властивість `Text` джерела. |
| Приймач | Елемент `Preview` і його властивість `Text`, до якої застосовано прив’язку. |
| Режим `Mode` | `OneWay` передає текст від поля до напису. |

Джерелом також може бути об’єкт C#. Для оновлення інтерфейсу після зміни звичайної властивості об’єкт має сповіщати WPF про зміну.

## Та сама прив’язка в C\#

У першому прикладі приберіть атрибут `Text="{Binding ...}"` з `Preview`. У `MainWindow.xaml.cs` додайте `using System.Windows.Controls;` і `using System.Windows.Data;` та встановіть прив’язку після `InitializeComponent()`.

```csharp
var binding = new Binding(nameof(TextBox.Text))
{
    ElementName = "Input",
    Mode = BindingMode.OneWay
};

Preview.SetBinding(TextBlock.TextProperty, binding);
```

**Результат виконання.** Напис оновлюється так само, як на зображенні вище. `BindingOperations.GetBinding(Preview, TextBlock.TextProperty)` повертає налаштування цієї прив’язки. `ClearBinding` прибирає прив’язку з однієї властивості, а `ClearAllBindings` — з усіх властивостей указаного елемента.
