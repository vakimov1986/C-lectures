# RadioButton

## Призначення

`RadioButton` дозволяє вибрати один варіант із групи. Якщо позначити інший варіант тієї самої групи, попередній вибір скидається.

## Групування

Задайте однакове значення `GroupName` для варіантів одного вибору. За допомогою `IsChecked="True"` можна вказати початковий варіант.

```xml
<StackPanel>
    <RadioButton GroupName="Delivery" Content="Самовивіз" IsChecked="True" />
    <RadioButton GroupName="Delivery" Content="Кур’єр" />
    <RadioButton GroupName="Delivery" Content="Пошта" />
</StackPanel>
```

На початку позначено «Самовивіз». Після вибору «Кур’єр» активним залишиться лише новий варіант. Для реакції на вибір можна використати подію `Checked`.

Якщо варіанти можна комбінувати, використовуйте [CheckBox](checkbox.md).

У лекції цей самий принцип показано на виборі страви. Без `GroupName` перемикачі в одній батьківській панелі автоматично утворюють групу.

```xml
<GroupBox Header="Вибрати страву" Padding="5">
    <StackPanel>
        <RadioButton IsChecked="True" Margin="3">Салат Олів’є</RadioButton>
        <RadioButton Margin="3">Котлети по-київськи</RadioButton>
        <RadioButton Margin="3">Оселедець під шубою</RadioButton>
        <Button Width="80" Margin="3">Замовити</Button>
    </StackPanel>
</GroupBox>
```

![Група перемикачів страв, у якій вибрано лише першу страву](../../images/wpf/controls/groupbox.png)

Ілюстрація з лекції. Коло з крапкою позначає вибраний варіант, інші кола порожні.
