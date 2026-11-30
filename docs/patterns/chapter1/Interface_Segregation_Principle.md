# Принцип розділення інтерфейсів (Interface Segregation Principle)

**Клієнт має залежати лише від операцій, які використовує.** Інтерфейси варто формувати навколо потреб клієнтів. Кілька пов’язаних операцій можуть належати одному інтерфейсу.

## Приклад із порушенням принципу

На касі потрібно друкувати чеки, а на кухні — друкувати етикетки. Спільний інтерфейс `ICafePrinter` вимагає обох операцій. Простий принтер чеків тоді змушений реалізувати метод друку етикетки, хоча такої можливості не має.

```csharp
interface ICafePrinter
{
    void PrintReceipt(string text);
    void PrintLabel(string text);
}

class ReceiptPrinter : ICafePrinter
{
    public void PrintReceipt(string text) => System.Console.WriteLine(text);

    public void PrintLabel(string text)
    {
        throw new System.NotSupportedException();
    }
}
```

## Приклад після зміни

Розділимо інтерфейс за потребами каси та кухні. Метод каси отримуватиме `IReceiptPrinter`, а метод кухні — `ILabelPrinter`. Скопіюйте цей приклад у `Program.cs` консольного проєкту.

```csharp
using System;

PrintAtCheckout(new ReceiptPrinter());
PrintInKitchen(new LabelPrinter());

static void PrintAtCheckout(IReceiptPrinter printer)
{
    printer.PrintReceipt("До сплати: 240 грн");
}

static void PrintInKitchen(ILabelPrinter printer)
{
    printer.PrintLabel("Замовлення №7");
}

interface IReceiptPrinter
{
    void PrintReceipt(string text);
}

interface ILabelPrinter
{
    void PrintLabel(string text);
}

class ReceiptPrinter : IReceiptPrinter
{
    public void PrintReceipt(string text) => Console.WriteLine($"Чек: {text}");
}

class LabelPrinter : ILabelPrinter
{
    public void PrintLabel(string text) => Console.WriteLine($"Етикетка: {text}");
}
```

**Результат виконання**

```text {.execution-result}
Чек: До сплати: 240 грн
Етикетка: Замовлення №7
```

## Що змінилося

Тепер каса працює з будь-яким пристроєм, що друкує чеки. Кухня працює з пристроями, що друкують етикетки. Пристрій, який підтримує обидві операції, може реалізувати обидва інтерфейси.

## Перевірте себе

Який тип параметра потрібен методу складу, якщо він друкує лише етикетки й ніколи не друкує чеки?
