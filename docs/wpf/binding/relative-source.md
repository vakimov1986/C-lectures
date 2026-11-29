# RelativeSource

`RelativeSource` знаходить джерело відносно елемента, на якому оголошено прив’язку.

## Self

`Self` означає, що джерелом є той самий елемент. У прикладі поле показує колір власного фону як текст. `TwoWay` дозволяє також змінити пензель через введення нового значення.

```xml
<TextBox x:Name="ColorBox" Background="White"
         Text="{Binding RelativeSource={RelativeSource Self}, Path=Background,
                        Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
```

**Результат виконання.** Замініть текст поля на `#DDD41111`. WPF перетворить допустимий запис кольору на пензель, і фон стане червоним, як на знімку з лекції.

![Текстове поле з кодом кольору та червоним фоном](../../images/wpf/binding/relative-self.png){ .brush-result width="420" }

## FindAncestor

`FindAncestor` шукає найближчого предка типу, заданого через `AncestorType`. Тут `TextBlock` отримує колір фону від зовнішнього `Grid`.

```xml
<Grid Background="Black">
    <TextBlock x:Name="AncestorText" Foreground="White"
               Text="{Binding RelativeSource={RelativeSource FindAncestor,
                              AncestorType={x:Type Grid}}, Path=Background}" />
</Grid>
```

**Результат виконання.** Білий текст на чорному фоні показує код кольору `#FF000000`.

![Білий текст #FF000000 на чорному фоні](../../images/wpf/binding/ancestor.png){ .brush-result width="420" }
