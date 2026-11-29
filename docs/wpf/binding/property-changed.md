# INotifyPropertyChanged

## Як інтерфейс дізнається про зміну

Якщо застосунок змінює звичайну властивість об’єкта C#, прив’язці потрібне сповіщення. Інтерфейс `INotifyPropertyChanged` задає подію `PropertyChanged`. У прикладі вона повідомляє про зміну лише властивості `Company`.

## Приклад

Замініть клас `Phone` із попереднього [прикладу з DataContext](sources.md) у файлі `Phone.cs`.

```csharp
using System.ComponentModel;

namespace BindingApp;

public class Phone : INotifyPropertyChanged
{
    private string company = "";

    public string? Title { get; set; }
    public int Price { get; set; }

    public string Company
    {
        get => company;
        set
        {
            if (company == value)
                return;

            company = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Company)));
        }
    }

    public event PropertyChangedEventHandler? PropertyChanged;
}
```

У `MainWindow.xaml` використайте такий вміст вікна.

```xml
<Window x:Class="BindingApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:local="clr-namespace:BindingApp"
        Title="Прив’язка даних" Width="360" Height="220">
    <Window.Resources>
        <local:Phone x:Key="nexusPhone" Title="Nexus X5" Company="Google" Price="25000" />
    </Window.Resources>
    <StackPanel Margin="12" DataContext="{StaticResource nexusPhone}">
        <TextBlock Text="Виробник" FontWeight="Bold" />
        <TextBlock x:Name="CompanyText" Text="{Binding Company}" />
        <Button x:Name="ChangeButton" Content="Змінити на LG" Margin="0,8,0,0"
                Click="ChangeCompany_Click" />
    </StackPanel>
</Window>
```

Додайте обробник у клас `MainWindow` у файлі `MainWindow.xaml.cs`.

```csharp
private void ChangeCompany_Click(object sender, RoutedEventArgs e)
{
    var phone = (Phone)Resources["nexusPhone"];
    phone.Company = "LG";
}
```

**Результат виконання.** Спочатку напис показує `Google`. Після натискання кнопки він одразу показує `LG`, бо сетер `Company` викликає `PropertyChanged`.

![Після натискання кнопки виробник змінився на LG](../../images/wpf/binding/notify.png){ .brush-result width="420" }
