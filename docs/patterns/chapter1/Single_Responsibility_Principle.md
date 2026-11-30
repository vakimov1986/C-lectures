# Принцип єдиної відповідальності (Single Responsibility Principle)

**Клас повинен мати одну відповідальність і, відповідно, лише одну причину для зміни.**

Відповідальність визначає, за яку частину роботи відповідає клас. Причина для зміни — це зміна вимог до цієї роботи. Наприклад, нові правила знижок стосуються розрахунку суми, а нові вимоги до вигляду чека — його оформлення. Це дві різні відповідальності, бо вимоги до них можуть змінюватися незалежно.

## Одна відповідальність може охоплювати кілька дій

Відповідальність класу `DocumentPrinter` — виконати завдання друку. Для цього потрібно підготувати документ, надрукувати його та зафіксувати результат. У навчальному прикладі повідомлення в консолі імітують ці три етапи.

```csharp
using System;

var printer = new DocumentPrinter();
printer.PrintDocument("Звіт");

class DocumentPrinter
{
    public void PrintDocument(string documentName)
    {
        PrepareDocument(documentName);
        Print(documentName);
        CompletePrintJob();
    }

    private void PrepareDocument(string documentName)
    {
        Console.WriteLine($"Підготовка документа: {documentName}");
    }

    private void Print(string documentName)
    {
        Console.WriteLine($"Друк документа: {documentName}");
    }

    private void CompletePrintJob()
    {
        Console.WriteLine("Статус завдання: завершено");
    }
}
```

**Результат виконання**

```text {.execution-result}
Підготовка документа: Звіт
Друк документа: Звіт
Статус завдання: завершено
```

Усі три методи працюють над одним завданням друку. Зміна параметрів підготовки або порядку етапів стосується тієї самої відповідальності — друку документа. Надсилання документа клієнтові електронною поштою має іншу мету й може змінюватися незалежно, тому це окрема відповідальність.

## Приклад із порушенням принципу

У кафе клас `Receipt` одночасно розраховує суму замовлення та формує текст чека. Правила ціноутворення й оформлення чека можуть змінюватися незалежно. Обидві зміни змушують редагувати один клас.

```csharp
class Receipt
{
    public decimal CalculateTotal(decimal unitPrice, int quantity)
    {
        return unitPrice * quantity;
    }

    public string Format(decimal unitPrice, int quantity)
    {
        decimal total = CalculateTotal(unitPrice, quantity);
        return $"До сплати: {total:0} грн";
    }
}
```

## Приклад після зміни

Винесемо розрахунок у `OrderTotalCalculator`, а оформлення — у `ReceiptFormatter`. Форматувальник отримує вже обчислену суму. Скопіюйте цей приклад у `Program.cs` консольного проєкту.

```csharp
using System;

var calculator = new OrderTotalCalculator();
var formatter = new ReceiptFormatter();

decimal total = calculator.Calculate(120m, 2);
Console.WriteLine(formatter.Format(total));

class OrderTotalCalculator
{
    public decimal Calculate(decimal unitPrice, int quantity)
    {
        return unitPrice * quantity;
    }
}

class ReceiptFormatter
{
    public string Format(decimal total)
    {
        return $"До сплати: {total:0} грн";
    }
}
```

**Результат виконання**

```text {.execution-result}
До сплати: 240 грн
```

## Що змінилося

Якщо з’явиться знижка від кількості, зміниться розрахунок. Якщо потрібно буде додати до чека підпис або змінити його вигляд, зміниться форматування. Клас може мати кілька методів, коли всі вони обслуговують одну відповідальність.

## Перевірте себе

Який клас потрібно змінити, якщо кафе додає знижку, але залишає вигляд чека без змін?
