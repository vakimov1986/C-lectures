# Пензлі

Пензель (`Brush`) визначає, чим заповнюється область. Наприклад, `Background` задає пензель фону, `Foreground` — пензель тексту, а `Fill` — пензель заповнення фігури.

Запис `Background="Blue"` задає суцільний синій пензель. У C# готовий пензель можна отримати як `Brushes.Blue` із простору імен `System.Windows.Media`.

## Вибір пензля

| Що потрібно | Пензель |
| --- | --- |
| Заповнити область одним кольором | [SolidColorBrush](solidcolorbrush.md) |
| Створити перехід уздовж прямої | [LinearGradientBrush](lineargradientbrush.md) |
| Створити перехід від початкової точки до краю еліпса | [RadialGradientBrush](radialgradientbrush.md) |
| Використати зображення | [ImageBrush](imagebrush.md) |
| Заповнити область рисунком із геометрії або інших об’єктів `Drawing` | [DrawingBrush](drawingbrush.md) |
| Використати вигляд елемента WPF | [VisualBrush](visualbrush.md) |

Режими повторення для `ImageBrush`, `DrawingBrush` і `VisualBrush` описано на сторінці [TileMode](tilemode.md).

Для відтворення результату вставте фрагмент XAML у вміст вікна WPF. Якщо у вікні вже є кореневий контейнер, додайте приклад усередину нього.
