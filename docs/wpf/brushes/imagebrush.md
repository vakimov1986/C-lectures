# ImageBrush

## Призначення

`ImageBrush` заповнює область зображенням, указаним у `ImageSource`.

Для прикладів завантажте [brush-sample.png](../../images/wpf/brushes/brush-sample.png), додайте його в папку `Images` проєкту WPF і встановіть для файлу **Build Action → Resource**. У прикладах шлях задано від кореня застосунку.

| Значення `Stretch` | Результат |
| --- | --- |
| `Fill` | Заповнює область повністю. Пропорції можуть змінитися. |
| `Uniform` | Уміщує зображення повністю, зберігаючи пропорції. |
| `UniformToFill` | Заповнює область зі збереженням пропорцій. Частина зображення може обрізатися. |
| `None` | Зберігає початковий розмір зображення. |

## Вибір фрагмента через Viewbox

`Viewbox` задає прямокутник джерела у форматі `x,y,ширина,висота`. У відносних координатах ширину й висоту обчислюють від розміру всього зображення.

```xml
<StackPanel Width="240" Background="Lavender">
    <Image Source="/Images/brush-sample.png" Height="100" />
    <Rectangle Height="100" Margin="0,8,0,0">
        <Rectangle.Fill>
            <ImageBrush ImageSource="/Images/brush-sample.png"
                        Stretch="Uniform" Viewbox="0.5,0.45,0.3,0.2" />
        </Rectangle.Fill>
    </Rectangle>
</StackPanel>
```

**Результат виконання.** Зверху видно все зображення, а знизу — збільшений фрагмент, заданий через `Viewbox`.

![Вихідне зображення зверху та збільшений фрагмент знизу](../../images/wpf/brushes/image-viewbox.png){ .brush-result width="330" }

Початок фрагмента розташований на 50% ширини та 45% висоти. Сам фрагмент має 30% від повної ширини й 20% від повної висоти зображення.

## Повторення зображення

```xml
<Rectangle Width="240" Height="120">
    <Rectangle.Fill>
        <ImageBrush ImageSource="/Images/brush-sample.png"
                    Viewport="0,0,0.25,0.25" TileMode="FlipXY" />
    </Rectangle.Fill>
</Rectangle>
```

**Результат виконання.** Зображення утворює сітку 4 × 4. Сусідні плитки дзеркально відбиваються.

![Зображення повторюється в чотирьох рядках і чотирьох стовпцях із дзеркальними плитками](../../images/wpf/brushes/image-tiles.png){ .brush-result width="330" }

`Viewport` задає місце й розмір першої плитки в області заповнення. Тут плитка займає чверть ширини й висоти. Детальніше про режими повторення див. [TileMode](tilemode.md).
