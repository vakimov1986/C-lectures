# Конвертери значень

## Коли потрібен конвертер

Конвертер потрібен, коли під час прив’язки слід перетворити значення за власним правилом. `IValueConverter.Convert` перетворює значення для приймача. `ConvertBack` виконує зворотне перетворення, якщо прив’язка передає зміни назад до джерела.

## Приклад із датою

Додайте в проєкт `BindingApp` файл `DateTimeToDateConverter.cs`.

```csharp
using System;
using System.Globalization;
using System.Windows;
using System.Windows.Data;

namespace BindingApp;

public class DateTimeToDateConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        if (value is not DateTime date)
            return DependencyProperty.UnsetValue;

        string format = parameter is "EN" ? "MM-dd-yyyy" : "dd.MM.yyyy";
        return date.ToString(format, CultureInfo.InvariantCulture);
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        return Binding.DoNothing;
    }
}
```

У `MainWindow.xaml.cs` додайте `using System;`, а після `InitializeComponent()` установіть дату як контекст вікна.

```csharp
DataContext = new DateTime(2016, 2, 12);
```

Додайте оголошення `xmlns:local="clr-namespace:BindingApp"` до `Window`. Замініть вміст вікна наступним фрагментом.

```xml
<StackPanel Margin="12" Language="en-US">
    <StackPanel.Resources>
        <local:DateTimeToDateConverter x:Key="DateConverter" />
    </StackPanel.Resources>
    <TextBlock x:Name="FormattedDate"
               Text="{Binding Mode=OneWay, Converter={StaticResource DateConverter}}" />
    <TextBlock x:Name="OriginalDate" Text="{Binding Mode=OneWay}" />
</StackPanel>
```

**Результат виконання.** Угорі конвертер показує дату `12.02.2016`. Унизу та сама дата відображається стандартним способом для заданої в прикладі мови.

![Два рядки з датою: 12.02.2016 і стандартне представлення з часом](../../images/wpf/binding/date.png){ .brush-result width="420" }

## Параметр конвертера

Замініть попередній `StackPanel` на цей. Середній рядок передає конвертеру параметр `EN`.

```xml
<StackPanel Margin="12" Language="en-US">
    <StackPanel.Resources>
        <local:DateTimeToDateConverter x:Key="DateConverter" />
    </StackPanel.Resources>
    <TextBlock x:Name="FormattedDate"
               Text="{Binding Mode=OneWay, Converter={StaticResource DateConverter}}" />
    <TextBlock x:Name="AlternateDate"
               Text="{Binding Mode=OneWay, Converter={StaticResource DateConverter},
                              ConverterParameter=EN}" />
    <TextBlock x:Name="OriginalDate" Text="{Binding Mode=OneWay}" />
</StackPanel>
```

**Результат виконання.** Тепер середній рядок показує `02-12-2016`, а перший зберігає формат `12.02.2016`.

![Три представлення дати, зокрема 12.02.2016 і 02-12-2016](../../images/wpf/binding/date-param.png){ .brush-result width="420" }

Аргумент `targetType` описує тип цільової властивості, `parameter` містить додатковий параметр, а `culture` передає культуру прив’язки. Цей приклад використовує фіксовані шаблони й одностороннє відображення, тому `ConvertBack` не виконує оновлення.
