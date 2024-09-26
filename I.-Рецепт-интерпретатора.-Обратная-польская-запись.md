### Об обратной польской записи

Пожалуй, одним из самых простых языков программирования, с интерпретации которого можно было бы начать, является калькулятор арифметических выражений, записанных в обратной польской записи. Типичная программа для такого калькулятора выглядит как-то так:
```
5 6 5 + * 7 -
```
Дословно можно расшифровать её так:
1. Положить на стек число 5
1. Положить на стек число 6
1. Положить на стек число 5
1. Снять со стека два операнда, выполнить над ними операцию сложения, и положить результат на стек
1. Снять со стека два операнда, выполнить над ними операцию умножения, и положить результат на стек
1. Положить на стек число 7
1. Снять со стека два операнда, выполнить над ними операцию вычитания, и положить результат на стек

Немного поразмыслив, приходим к выводу, что данная запись аналогична вычислению следующего выражения:
```
Sub(Mul(5, Add(6, 5)), 7)
```

Или же привычного нам инфиксного выражения вида:
```
5 * (6 + 5) - 7
```

Как можно заметить, у инфиксной записи есть как преимущества в виде читабельности, так и недостатки в виде необходимости учитывать приоритет выполнения операций. В дальнейшем мы ещё поразбираемся с деталями разбора инфиксных выражений и парсинга в целом, но в данной главе мы этому уделять внимания не будем никакого.

### Рецепт интерпретатора

Итак, мы разобрались, что программа на языке с обратной польской записью представляет собой линейный набор простых команд "ассемблера".
Этот набор команд сам по себе является ни больше ни меньше чем просто данными, которые можно было бы записать как-то так:
```csharp
var myProgramData = new[] { 
    Operation.Put(5), 
    Operation.Put(6), 
    Operation.Put(5), 
    Operation.Add, 
    Operation.Mul, 
    Operation.Put(7), 
    Operation.Sub 
};
```

Что можно сделать с этими данными? 
1. Можно неким образом выполнить эти команды последовательно и выдать пользователю результат
1. Либо мы могли бы преобразовать (скомпилировать) эти данные в исходный код на языке программирования C
1. Мы могли бы проанализировать эти данные и дать ответ о неких свойствах написанной программы, к примеру, должна ли эта программа компилироваться в исходный код на языке C или же мы в ней написали полнейшую околесицу

Итак, как вы могли догадаться:
> Интерпретатор это программа, которая берёт данные и проделывает над ними некую работу, желательно полезную. Другими словами, интерпретирует эти данные в нужном ей русле.

Мы в данной главе сконцентрируем своё внимание на первом варианте интерпретации набора команд (то есть, на фактическом их последовательном выполнении).

### Исключительные ситуации или ошибки времени выполнения

Мы будем реализовывать вариант калькулятора обратной польской записи, который имеет в своём арсенале:
1. Уже известную нам операцию укладывания на стек вещественного числа
1. Бинарные операции умножения, деления, сложения и вычитания
1. Унарные операции взятия квадратного корня, вычисления синуса, косинуса и тангенса

Какие проблемные ситуации могут возникнуть во время выполнения?
1. На стеке может не оказаться достаточного количества операндов (бинарные операции требуют наличия хотя бы двух, унарные — хотя бы одного операнда)
1. В случае деления мы можем попытаться поделить на ноль
1. В случае квадратного корня мы можем попытаться взять его от отрицательного числа
1. В случае если вообще никаких операций не выполнялось стек будет пуст, и результат вычислений соответственно тоже неоткуда будет взять

При возникновении любой подобной ситуации интерпретатор обязан прекратить свою работу и просигнализировать пользователю об ошибке.
Это называется ошибкой времени исполнения или исключительной ситуацией. Путей решения может быть как всегда несколько:
1. Мы можем написать наш интерпретатор в виде процедуры, которая последовательно считывает операции, проверяет условия их выполнимости, и если они не выполняются, выбрасывается исключение соответствующего типа. В противном случае она продолжает выполнять операции и в конце выводит результат операций
1. Интерпретатор вызывает у каждой операции её собственный метод для вычисления. Каждая операция возвращает результат своей работы, который является либо успешным, либо содержит ошибку. В случае ошибочного результата этот результат становится результатом выполнения всего выражения, иначе работа продолжается. Сам интерпретатор так же возвращает результат

###  Знакомимся с первыми помощниками. Типы-суммы

Давайте создадим новый проект консольного приложения на языке C#. Называем как нам нравится, я в моём случае выбрал название ReversePolishNotation. Так же создадим проект для юнит тестов основанный на NUnit, и добавим наш основной проект в его References.

Работу интерпретатора сложно представить без абстрактного синтаксического дерева или аналогичной ему структуры, хранящей данные о программе. Обычно эти данные имеют древовидную структуру и представляются с помощью типов-сумм, в случае C# мы обычно имеем ввиду под этим некоторую иерархию типов, унаследованную от общего интерфейса.

Для обратной польской записи мы имеем необходимость завести как раз такую иерархию для типов операций. Создадим новый файл IOperation.cs и напишем там следующий код:
```csharp
public interface IOperation : IEquatable<IOperation>
{
    public class Put : IOperation
    {
        public readonly double Number;

        public Put(double number) => Number = number;

        public bool Equals(IOperation other) =>
            other is Put putOp &&
            Number.Equals(putOp.Number);

        public override string ToString() => $"Put({Number})";
    }
    
    public class Add : IOperation
    {
        public bool Equals(IOperation other) => other is Add;
        public override string ToString() => "Add";
    }
    
    public class Sub : IOperation
    {
        public bool Equals(IOperation other) => other is Sub;
        public override string ToString() => "Sub";
    }
    
    public class Mul : IOperation
    {
        public bool Equals(IOperation other) => other is Mul;
        public override string ToString() => "Mul";
    }
    
    public class Div : IOperation
    {
        public bool Equals(IOperation other) => other is Div;
        public override string ToString() => "Div";
    }
    
    public class Sin : IOperation
    {
        public bool Equals(IOperation other) => other is Sin;
        public override string ToString() => "Sin";
    }
    
    public class Cos : IOperation
    {
        public bool Equals(IOperation other) => other is Cos;
        public override string ToString() => "Cos";
    }
    
    public class Tan : IOperation
    {
        public bool Equals(IOperation other) => other is Tan;
        public override string ToString() => "Tan";
    }
    
    public class Sqrt : IOperation
    {
        public bool Equals(IOperation other) => other is Sqrt;
        public override string ToString() => "Sqrt";
    }
}
```

Здесь мы имеем базовый тип интерфейса для операции, и внутри него вложена иерархия наследников, представляющих собой конкретные операции. 
Заметим, что наш интерфейс реализует IEquatable<IOperation>, это будет полезно для написания тестов. Перегрузка ToString поможет нам печатать содержимое операций в приятном виде.

Добавим так же вспомогательный класс для более приятной работы с операциями:
```csharp
public static class Operation
{
    public static IOperation Put(double number) => new IOperation.Put(number);
    public static readonly IOperation Add = new IOperation.Add();
    public static readonly IOperation Sub = new IOperation.Sub();
    public static readonly IOperation Mul = new IOperation.Mul();
    public static readonly IOperation Div = new IOperation.Div();
    public static readonly IOperation Sin = new IOperation.Sin();
    public static readonly IOperation Cos = new IOperation.Cos();
    public static readonly IOperation Tan = new IOperation.Tan();
    public static readonly IOperation Sqrt = new IOperation.Sqrt();
}
```
Написанного нами кода будет достаточно, чтобы написать наш первый интерпретатор. Давайте добавим в статический класс Operation новый метод:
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
                    EvalBinary((lhs, rhs) => lhs + rhs);
                    break;
                case IOperation.Sub:
                    EvalBinary((lhs, rhs) => lhs - rhs);
                    break;
                case IOperation.Mul:
                    EvalBinary((lhs, rhs) => lhs * rhs);
                    break;
                case IOperation.Div:
                    EvalBinary((lhs, rhs) =>
                    {
                        if (Math.Abs(rhs) < Double.Epsilon)
                            throw new DivideByZeroException();
                        return lhs / rhs;
                    });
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
                    EvalUnary(v =>
                    {
                        if (v < 0.0)
                            throw new ArgumentOutOfRangeException();
                        return Math.Sqrt(v);
                    });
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

Напишем теперь в нашем Program.cs первый код который должен запустить нашу программу:
```csharp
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

Время написать наш первый пакет тестов для интерпретатора. Создадим в проекте для тестов новый файл OperationTests.cs и напишем там код следующего содержания:
```csharp
public class OperationTests
{
    [Test]
    public void TestImperativeEvaluation()
    {
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Cos), Is.EqualTo(Math.Cos(5)));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Sin), Is.EqualTo(Math.Sin(5)));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Tan), Is.EqualTo(Math.Tan(5)));
        Assert.That(Operation.Eval(Operation.Put(5), Operation.Sqrt), Is.EqualTo(Math.Sqrt(5)));

        Assert.Catch<ArgumentOutOfRangeException>(() => Operation.Eval(Operation.Put(-5), Operation.Sqrt));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Cos));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Sin));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Tan));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Sqrt));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Add));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Sub));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Mul));
        Assert.Catch<InvalidOperationException>(() => Operation.Eval(Operation.Put(5), Operation.Div));
        Assert.Catch<DivideByZeroException>(() => Operation.Eval(Operation.Put(5), Operation.Put(0), Operation.Div));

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
            Is.EqualTo(48)
        );
    }
}
```