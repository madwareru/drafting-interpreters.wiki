Итак, мы подготовили данные. Самое время их интерпретировать

### Интерфейс

Самое время вспомнить, что все команды оперируют стеком. Какие-то команды в него пишут, какие-то читают из него и пишут. Команды выполняются последовательно, и результатом работы программы является значение, лежащее на вершине стека. Напишем в статическом классе `Operation` новый метод, который дословно повторяет это поведение:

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
1. Массив операций был пуст, что привело к пустому стеку в конце выполнения метода Eval, а судя по документации метода [Pop](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.stack-1.pop?view=net-8.0) это приводит к [InvalidOperatoionException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception?view=net-8.0)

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

Проанализируем поведение операции. Тело метода говорит нам дословно, что всё, что делает операция это кладёт на стек очередное число. Почитаем [документацию метода Push](https://learn.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1.Push?view=net-8.0), упоминаний исключений не встречаем, стало быть, операция всегда отрабатывает успешно, и не приводит к исключительным ситуациям в обычных ситуациях. Но при `null` в `stack` мы всё таки получим `NullPointerException`