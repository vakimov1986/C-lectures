# Button

## Призначення

`Button` запускає дію після натискання. Напис або інший [вміст кнопки](content-and-header.md) задається через `Content`.

## Подія Click

Додайте кнопку до розмітки вікна.

```xml
<Button Content="Підтвердити" Click="ConfirmButton_Click" />
```

Додайте відповідний обробник усередину класу `MainWindow` у файлі `MainWindow.xaml.cs`.

```csharp
private void ConfirmButton_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("Дію підтверджено.");
}
```

Після натискання відкриється повідомлення. `RoutedEventArgs` і `MessageBox` доступні через простір імен `System.Windows`.

![Кнопка «Підтвердити» у вікні WPF](../../images/wpf/controls/button.png)

Кнопка з прикладу до натискання.

## Кнопки підтвердження й скасування

- `IsDefault="True"` робить кнопку типовою дією для Enter, якщо поточний елемент не обробляє цю клавішу сам.
- `IsCancel="True"` дозволяє активувати кнопку клавішею Esc. Дію скасування визначають у контексті вікна або діалогу.

Для повторення дії під час утримання використовуйте [RepeatButton](repeatbutton.md).
