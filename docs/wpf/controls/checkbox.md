# CheckBox

## Призначення

`CheckBox` — прапорець для незалежного вибору. У групі прапорців користувач може позначити кілька варіантів або залишити всі порожніми.

## Приклад

```xml
<StackPanel>
    <CheckBox Content="Отримувати сповіщення" IsChecked="True" />
    <CheckBox Content="Зберігати історію" />
</StackPanel>
```

Зміна одного прапорця не змінює стан іншого.

## Третій стан

```xml
<StackPanel>
    <CheckBox IsThreeState="True" IsChecked="False" Height="20" Content="Не відмічено" />
    <CheckBox IsThreeState="True" IsChecked="True" Height="20" Content="Відмічено" />
    <CheckBox IsThreeState="True" IsChecked="{x:Null}" Height="20" Content="Невизначено" />
</StackPanel>
```

![Три прапорці: порожній, із позначкою та в невизначеному стані](../../images/wpf/controls/checkbox.png)

На ілюстрації з лекції підписи відрізняються від наведеного XAML. Стани в тому самому порядку: порожній, позначений і невизначений.

Невизначений стан зручно використовувати для позначення часткового вибору. У цьому фрагменті він задається як початковий для третього прапорця. Підрахунок вибраних елементів залежить від логіки застосунку. Тип `IsChecked` і відповідні події описано на сторінці [ToggleButton](togglebutton.md).
