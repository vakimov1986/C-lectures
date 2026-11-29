# Джерело та DataContext

## Модель для прикладів

Створіть проєкт WPF з іменем `BindingApp`. Додайте в нього файл `Phone.cs`. Якщо ваш проєкт має інший простір імен, використайте його в C# і в оголошенні `xmlns:local` у XAML.

```csharp
namespace BindingApp;

public class Phone
{
    public string? Title { get; set; }
    public string Company { get; set; } = "";
    public int Price { get; set; }
}
```

## Явне джерело через Source

`Source` задає конкретний об’єкт. Тут телефон створюється в ресурсах вікна, а `StaticResource` знаходить його за ключем `nexusPhone`.

```xml
<Window x:Class="BindingApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:local="clr-namespace:BindingApp"
        Title="Прив’язка даних" Width="360" Height="220">
    <Window.Resources>
        <local:Phone x:Key="nexusPhone" Title="Nexus X5" Company="Google" Price="25000" />
    </Window.Resources>
    <StackPanel Margin="12">
        <TextBlock Text="Модель" FontWeight="Bold" />
        <TextBlock x:Name="PhoneTitle"
                   Text="{Binding Source={StaticResource nexusPhone}, Path=Title}" />
    </StackPanel>
</Window>
```

**Результат виконання.** Під заголовком «Модель» видно значення `Title` з об’єкта `Phone`.

![Під заголовком «Модель» показано Nexus X5](../../images/wpf/binding/source.png){ .brush-result width="420" }

## Спільне джерело через DataContext

У тому самому вікні залиште `Window.Resources` і замініть `StackPanel` на цю сітку. Дочірні елементи успадковують її `DataContext`, тому достатньо вказати шлях до потрібної властивості.

```xml
<Grid Margin="12" DataContext="{StaticResource nexusPhone}">
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <TextBlock Text="Модель" FontWeight="Bold" />
    <TextBlock Text="Виробник" Grid.Column="1" FontWeight="Bold" />
    <TextBlock Text="Ціна" Grid.Column="2" FontWeight="Bold" />
    <TextBlock x:Name="PhoneTitle" Text="{Binding Title}" Grid.Row="1" />
    <TextBlock Text="{Binding Company}" Grid.Row="1" Grid.Column="1" />
    <TextBlock Text="{Binding Price}" Grid.Row="1" Grid.Column="2" />
</Grid>
```

**Результат виконання.** Три стовпці показують модель, виробника й ціну одного телефона.

![Модель Nexus X5, виробник Google і ціна 25000](../../images/wpf/binding/context.png){ .brush-result width="420" }

## Значення null і помилковий шлях

Приберіть `Title="Nexus X5"` в оголошенні ресурсу й замініть сітку на цей фрагмент.

```xml
<StackPanel Margin="12" DataContext="{StaticResource nexusPhone}">
    <TextBlock x:Name="NullTitle"
               Text="{Binding Title, TargetNullValue=Модель не вказано}" />
    <TextBlock x:Name="InvalidPath"
               Text="{Binding UnknownProperty, FallbackValue=Властивість не знайдено}" />
</StackPanel>
```

**Результат виконання.** Властивість `Title` існує й має значення `null`, тому перший рядок показує `TargetNullValue`. Шлях `UnknownProperty` не знаходиться, тому другий показує `FallbackValue`.

![Два рядки з різними підстановками для null і помилкового шляху](../../images/wpf/binding/null.png){ .brush-result width="420" }
