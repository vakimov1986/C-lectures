# Принцип інверсії залежностей (Dependency Inversion Principle)

## Визначення принципу

**Принцип інверсії залежностей (DIP)** складається з двох положень.

1. **Модулі верхнього рівня не повинні залежати від модулів нижнього рівня.** Обидва рівні мають залежати від абстракцій.
2. **Абстракції не повинні залежати від деталей реалізації.** Деталі реалізації мають залежати від абстракцій.

Джерело формулювання — [Robert C. Martin, Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf).

## Що таке модуль верхнього рівня

Модуль верхнього рівня визначає **що має зробити програма**. У прикладі нижче це `OrderService`. Він виконує правило сценарію: після підтвердження замовлення потрібно повідомити клієнта.

Модуль нижнього рівня визначає **як виконати конкретну операцію**. У нашому прикладі це `ConsoleNotifier`, який виводить повідомлення в консоль. Інша реалізація могла б передати повідомлення в застосунок.

![Пряма залежність: OrderService залежить від ConsoleNotifier](../../images/patterns/dip-direct-dependency.svg)

Стрілка показує, який тип потрібен іншому типу в його коді. Тут `OrderService` напряму використовує `ConsoleNotifier`. Заміна способу сповіщення потребуватиме зміни `OrderService`.

## Як інвертується залежність

`IOrderNotifier` описує операцію, потрібну сценарію — надіслати повідомлення. `OrderService` викликає цю операцію через інтерфейс. `ConsoleNotifier` реалізує той самий інтерфейс.

![Після інверсії OrderService використовує IOrderNotifier, а ConsoleNotifier реалізує цей інтерфейс](../../images/patterns/dip-inverted-dependency.svg)

Під час виконання `OrderService` і далі запускає сповіщення. У коді обидві залежності тепер спрямовані до контракту, а конкретний спосіб сповіщення вибирається в точці запуску програми.

## Приклад із порушенням принципу

Після підтвердження замовлення потрібно надіслати повідомлення. Клас `OrderService` сам створює `ConsoleNotifier`, тому вибір способу сповіщення закріплений усередині сценарію.

```csharp
class OrderService
{
    private readonly ConsoleNotifier notifier = new ConsoleNotifier();

    public void Confirm(int orderNumber)
    {
        notifier.Send($"Замовлення №{orderNumber} підтверджено.");
    }
}
```

## Приклад після зміни

Сценарію потрібна операція `Send`. Опишемо її в `IOrderNotifier`, а конкретний спосіб сповіщення виберемо в коді запуску й передамо через конструктор. Скопіюйте цей приклад у `Program.cs` консольного проєкту.

```csharp
using System;

var consoleService = new OrderService(new ConsoleNotifier());
consoleService.Confirm(7);

var recorder = new RecordingNotifier();
var testService = new OrderService(recorder);
testService.Confirm(8);
Console.WriteLine($"Запис для перевірки: {recorder.LastMessage}");

interface IOrderNotifier
{
    void Send(string message);
}

class OrderService
{
    private readonly IOrderNotifier notifier;

    public OrderService(IOrderNotifier notifier)
    {
        this.notifier = notifier;
    }

    public void Confirm(int orderNumber)
    {
        notifier.Send($"Замовлення №{orderNumber} підтверджено.");
    }
}

class ConsoleNotifier : IOrderNotifier
{
    public void Send(string message) => Console.WriteLine(message);
}

class RecordingNotifier : IOrderNotifier
{
    public string LastMessage { get; private set; } = "";

    public void Send(string message) => LastMessage = message;
}
```

**Результат виконання**

```text {.execution-result}
Замовлення №7 підтверджено.
Запис для перевірки: Замовлення №8 підтверджено.
```

## Що змінилося

`OrderService` використовує контракт `IOrderNotifier`. `ConsoleNotifier` і `RecordingNotifier` реалізують той самий контракт. Передавання реалізації через конструктор — це ін’єкція залежності. Інверсія залежностей полягає в тому, що сценарій працює через абстракцію, а вибір реалізації відбувається в коді запуску.

## Перевірте себе

Де потрібно вибрати новий спосіб сповіщення, якщо замість консолі кафе хоче надсилати повідомлення в застосунок?
