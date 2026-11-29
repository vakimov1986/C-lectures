# Форматування значень

## StringFormat

`StringFormat` перетворює значення прив’язки на рядок за шаблоном. `{0}` позначає місце для значення, а `{0:C}` форматує його як грошову суму. Позначення валюти залежить від культури форматування.

Використайте клас `Phone` та оголошення `Window.Resources` зі [сторінки про джерело](sources.md). У цьому прикладі ресурс `nexusPhone` має `Price="25000"`.

```xml
<StackPanel Margin="12" DataContext="{StaticResource nexusPhone}">
    <TextBlock x:Name="PriceText"
               Text="{Binding Price, StringFormat='Підсумкова ціна {0} гривень'}" />
    <TextBlock Language="uk-UA" Text="{Binding Price, StringFormat={}{0:C}}" />
    <Button Margin="0,8,0,0" Content="{Binding Price}"
            ContentStringFormat="Ціна: {0} грн" />
</StackPanel>
```

**Результат виконання.** У першому рядку видно «Підсумкова ціна 25000 гривень», у другому — суму у форматі української культури. Кнопка форматує власний `Content` через `ContentStringFormat`.

![Ціна телефона у двох текстових рядках і на кнопці](../../images/wpf/binding/format.png){ .brush-result width="420" }

Якщо значення `StringFormat` починається з фігурної дужки, префікс `{}` позначає, що далі йде текст шаблону. Для заголовка елемента існує `HeaderStringFormat`, а для текстового відображення елементів списку — `ItemStringFormat`.
