### Реализация интерпретатора

Возвращаясь к идее рецепта интерпретатора, подумаем какие данные у нас имеются, каков их смысл, и что с ними предстоит сделать.

У нас есть набор операций и стек. Стек это тоже данные нашей программы, можно считать его "почтовым ящиком" для общения между операциями. Все операции кладут значения на вершину стека, а какие-то ещё и снимают значения для своих нужд. Операции выполняются последовательно, при этом у каждой операции есть так же своё описанное поведение, отвечающее на вопрос "как операция трактует данные и что она с ними делает". Операции производят свою работу и результатом работы программы является значение, лежащее на вершине стека. 

Напишем в статическом классе `Operation` новый метод, который дословно повторяет это поведение:

```csharp
public static class Operation
{
    // ...
    public static double Eval(params IOperation[] operations)
    {
        var stack = new Stack<double>();
        foreach (var op in operations)
            op.Eval(stack);
        return stack.Pop();
    }
}
```

В такой метод можно будет передать как заготовленную последовательность команд, так и вызывать его с набором команд передающимся как аргументы:
```csharp
// Эти вызовы эквивалентны
var testProgram = new[] { Operation.Put(2), Operation.Put(2), Operation.Add };
var a = Operation.Eval(testProgram);
var b = Operation.Eval(Operation.Put(2), Operation.Put(2), Operation.Add);
```

Проанализируем поведение нашего метода. В каких случаях может возникнуть исключительная ситуация? Скорей всего таких случаев будет четыре:
1. В качестве какой либо из операций пользователь передал `null`. В таком случае нас ждёт встреча с [NullReferenceException](https://learn.microsoft.com/en-us/dotnet/api/system.nullreferenceexception?view=net-8.0)
1. Сам массив был `null`, результат аналогичный предыдущему пункту
1. Выполнение какой-то из операций выбросило исключение
1. Массив операций был пуст, что привело к пустому стеку в конце выполнения метода Eval, а судя по документации метода [Pop](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.stack-1.pop?view=net-8.0) это приводит к [InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception?view=net-8.0)

Заметим, что пока что наш код компилироваться не будет, так как у интерфейса IOperation нет метода Eval. Добавим его:
```csharp
public interface IOperation
{
    public void Eval(Stack<double> stack);
    // ...
}
```

Метод принимает стек по ссылке для дальнейших манипуляций с ним. Так как сам стек является ссылочным типом, нужды явно прописывать `ref` в сигнатуре у нас нет. Теперь нужно реализовать этот метод для всех операций.

### Реализация операции `Put`

```
public class Put : IOperation
{
    // ...
    public void Eval(Stack<double> stack) => stack.Push(Number);
}
```

Проанализируем поведение операции. Тело метода говорит нам дословно, что всё, что делает операция это кладёт на стек очередное число, о значении которого мы знали из тела операции. Почитаем [документацию метода Push](https://learn.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1.Push?view=net-8.0), упоминаний исключений не встречаем, стало быть, операция всегда отрабатывает успешно, и не приводит к исключительным ситуациям в обычных ситуациях. Но при `null` в `stack` мы всё таки получим `NullReferenceException`.

### Реализация операции `Add`

```csharp
public class Add : IOperation
{
    // ...
    public void Eval(Stack<double> stack)
    {
        var rhs = stack.Pop();
        var lhs = stack.Pop();
        stack.Push(lhs + rhs);
    }
}
```

Данная операция так же как и предыдущая упадёт с `NullReferenceException` если в `stack` будет `null`, так же она снимает со стека значения, и если на стеке не было достаточно операндов, пользователь получит `InvalidOperationException`. В противном случае мы считаем вершину стека правым операндом (rhs), следующий за ней элемент считаем левым операндом(lhs), из них получается сумма, которая кладётся на вершину стека.

### Реализация операции `Div`

```csharp
public class Div : IOperation
{
    // ...
    public void Eval(Stack<double> stack)
    {
        var rhs = stack.Pop();
        var lhs = stack.Pop();
        stack.Push(Math.Abs(rhs) < double.Epsilon ? throw new DivideByZeroException() : lhs / rhs);
    }
}
```

Тут мы добавляем немного собственной семантики. В случае с C# при делении вещественных значений на ноль исключение не падает, вместо этого значение становится [PositiveInfinity](https://learn.microsoft.com/en-us/dotnet/api/system.double.positiveinfinity?view=net-8.0#system-double-positiveinfinity) или [NegativeInfinity](https://learn.microsoft.com/en-us/dotnet/api/system.double.negativeinfinity?view=net-8.0) в зависимости от знака в числителе. Нас это не устраивает в нашем калькуляторе, поэтому мы в такой ситуации форсируем выбрасывание исключения [DivideByZeroException](https://learn.microsoft.com/en-us/dotnet/api/system.dividebyzeroexception?view=net-8.0). В остальном исключительные ситуации всё те же что и в случае с операцией `Add`, как и правила по выбору левого и правого операндов.

### Реализация операции `Sqrt`

```csharp
public class Sqrt : IOperation
{
    // ...
    public void Eval(Stack<double> stack)
    {
        var operand = stack.Pop();
        stack.Push(operand < 0.0 ? throw new ArgumentOutOfRangeException() : Math.Sqrt(operand));
    }
}
```

Так же как и в случае с `Div`, мы добавляем немного своего поведения. В случае C# взятие квадратного корня приводит к получению [NaN](https://learn.microsoft.com/en-us/dotnet/api/system.double.nan?view=net-8.0), мы же вместо этого бросаем исключение [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-8.0). В остальном исключительные ситуации всё те же, что и в случае с предыдущими двумя операциями.

### Тестирование интерпретатора

Интерпретатор готов, самое время проверить его работу

> _**Упражнение I.5.1**_ Модифицируйте файл `Program.cs` для вычисления и печати результата какой-нибудь простой программы для калькулятора обратной польской нотации

> _**Упражнение I.5.2**_ Напишите юнит тесты для всех команд интерпретатора. Учтите так же все исключительные ситуации, упомянутые в данном разделе

> _**Упражнение I.5.3**_ (Опционально) Добавьте новые операции по вашему вкусу, реализуйте их поведение

> _**Упражнение I.5.4**_ Попробуйте ответить на вопрос, можем ли мы добавить в наш интерпретатор возможность сохранять значение из стека в именованных переменных и далее использовать его. Какие модификации потребуется проделать над методами Operation.Eval и IOperation.Eval для добавления таких возможностей и какие новые операции будут необходимы?

Посмотреть на пример реализации актуальный для данной части туториала можно [тут](https://github.com/madwareru/drafting-interpreters/tree/v0.1.1)