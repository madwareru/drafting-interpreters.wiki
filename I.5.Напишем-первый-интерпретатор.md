Итак, мы подготовили данные. Самое время их интерпретировать

Самое время вспомнить, что все команды оперируют стеком. Какие-то команды в него пишут, какие-то читают из него и пишут, а результатом работы программы является значение, лежащее на вершине стека. Напишем в статическом классе `Operation` новый метод:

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