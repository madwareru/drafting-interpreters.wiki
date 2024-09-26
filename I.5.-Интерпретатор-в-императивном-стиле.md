Написанного в предыдущем разделе кода будет достаточно, чтобы написать наш первый интерпретатор. Давайте добавим в статический класс `Operation` новый метод `Eval`:
```csharp
public static class Operation
{
    // ...
    public static double Eval(params IOperation[] ops)
    {
        var stack = new Stack<double>();
        
        void EvalBinary(Func<double, double, double> func)
        {
            // Если в стеке было меньше 2 операндов, будет брошено InvalidOperationException
            var rhs = stack.Pop();
            var lhs = stack.Pop();
            stack.Push(func(lhs, rhs));
        }
        
        void EvalUnary(Func<double, double> func)
        {
            // Если в стеке было меньше 1 операнда, будет брошено InvalidOperationException
            var operand = stack.Pop();
            stack.Push(func(operand));
        }
        
        foreach (var op in ops)
        {
            switch (op)
            {
                case IOperation.Put put:
                    stack.Push(put.Number);
                    break;
                case IOperation.Add:
                    EvalBinary((l, r) => l + r);
                    break;
                case IOperation.Sub:
                    EvalBinary((l, r) => l - r);
                    break;
                case IOperation.Mul:
                    EvalBinary((l, r) => l * r);
                    break;
                case IOperation.Div:
                    EvalBinary((l, r) => Math.Abs(r) < double.Epsilon ? throw new DivideByZeroException() : l / r);
                    break;
                case IOperation.Cos:
                    EvalUnary(Math.Cos);
                    break;
                case IOperation.Sin:
                    EvalUnary(Math.Sin);
                    break;
                case IOperation.Tan:
                    EvalUnary(Math.Tan);
                    break;
                case IOperation.Sqrt:
                    EvalUnary(v => v < 0.0 ? throw new ArgumentOutOfRangeException() : Math.Sqrt(v));
                    break;
                default:
                    throw new ArgumentOutOfRangeException(nameof(op));
            }
        }

        // Если стек был пуст, будет брошено InvalidOperationException
        return stack.Pop();
    }
}
```

Данный метод создаёт новый стек, далее последовательно бежит по переданным ему операциям и пытается выполнить каждую из них. В отдельных ситуациях возникают исключения, в таком случае последовательное выполнение прервётся и пользователь будет вынужден либо словить это исключение и обработать, либо же он посмотрит на падение своего приложения с исключением. 

Самое время проверить наш код на работоспрособность. Напишем в нашем `Program.cs` код следующего содержимого:
```csharp
using ReversePolishNotation;

Console.WriteLine(
    Operation.Eval(
        Operation.Put(5), 
        Operation.Put(6), 
        Operation.Put(5), 
        Operation.Add, 
        Operation.Mul, 
        Operation.Put(7), 
        Operation.Sub 
    )
);

```

Запустим приложение, если вы не совершили ошибок, в консоли должно быть напечатано число 48.

Но проверять таким образом интерпретатор на работоспособность было бы утомительно. Чтобы проверить все возможные случаи на которые может натолкнуться интерпретатор, нам пришлось бы множество раз переписывать нашу программу и проверять как она будет вести с разными данными на входе. Это не дело и самое время написать наш первый пакет тестов для интерпретатора. Создадим в проекте для тестов новый файл OperationTests.cs и напишем там код следующего содержания:
```csharp
using ReversePolishNotation;

namespace ReversePolishNotationTests;

public class OperationTests
{
    [Test]
    public void TestBinaryOperationsImperative()
    {
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Put(7), Operation.Add), Is.EqualTo(12).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(9), Operation.Put(7), Operation.Mul), Is.EqualTo(63).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Put(7), Operation.Sub), Is.EqualTo(-2).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(7), Operation.Put(5), Operation.Sub), Is.EqualTo(2).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Put(2), Operation.Div), Is.EqualTo(2.5).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(2), Operation.Put(5), Operation.Div), Is.EqualTo(0.4).Within(0.00001));
    }
    
    [Test]
    public void TestUnaryOperationsImperative()
    {
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Cos), Is.EqualTo(Math.Cos(5)).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Sin), Is.EqualTo(Math.Sin(5)).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Tan), Is.EqualTo(Math.Tan(5)).Within(0.00001));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Sqrt), Is.EqualTo(Math.Sqrt(5)).Within(0.00001));
    }
    
    [Test]
    public void TestExceptionsImperative()
    {
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Cos));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Sin));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Tan));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Sqrt));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Add));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Sub));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Mul));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Div));
        Assert.Catch<ArgumentOutOfRangeException>(() => Operation.Eval(Operation.Put(-5), Operation.Sqrt));
        Assert.Catch<DivideByZeroException>(() => Operation.Eval(Operation.Put(5), Operation.Put(0), Operation.Div));
    }
    
    [Test]
    public void TestImperativeEvaluation()
    {
        Assert.That(
            Operation.Eval(
                Operation.Put(5), 
                Operation.Put(6), 
                Operation.Put(5), 
                Operation.Add, 
                Operation.Mul, 
                Operation.Put(7), 
                Operation.Sub 
            ), 
            Is.EqualTo(48).Within(0.00001)
        );
        
        Assert.That(
            Operation.Eval(
                Operation.Put(2), 
                Operation.Put(2), 
                Operation.Put(2), 
                Operation.Add, 
                Operation.Mul
            ), 
            Is.EqualTo(8).Within(0.00001)
        );
        
        Assert.That(
            Operation.Eval(
                Operation.Put(2), 
                Operation.Put(2), 
                Operation.Put(2), 
                Operation.Mul, 
                Operation.Add
            ), 
            Is.EqualTo(6).Within(0.00001)
        );
        
        Assert.That(
            Operation.Eval(
                Operation.Put(2), 
                Operation.Put(2), 
                Operation.Put(2), 
                Operation.Sub, 
                Operation.Sub
            ), 
            Is.EqualTo(2).Within(0.00001)
        );
        
        Assert.That(
            Operation.Eval(
                Operation.Put(2), 
                Operation.Put(2), 
                Operation.Sub, 
                Operation.Put(2), 
                Operation.Sub
            ), 
            Is.EqualTo(-2).Within(0.00001)
        );
    }
}
```

Здесь мы проверяем почти все возможные ситуации когда ожидаются исключительные ситуации, так же проверяем базовые операции на предмет их работы в том виде как мы от них ожидаем с максимально минимальным необходимым для такой проверки вводом, и в отдельном тесте убеждаемся, что небольшой набор программ для калькулятора в обратной польской нотации работают так, как от них ожидается