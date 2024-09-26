###  Знакомимся с первыми помощниками. Типы-суммы

Давайте создадим новый проект консольного приложения на языке C#. Называем как нам нравится, я в моём случае выбрал название ReversePolishNotation. Так же создадим проект для юнит тестов основанный на NUnit, и добавим наш основной проект в его References.

Работу интерпретатора сложно представить без абстрактного синтаксического дерева или аналогичной ему структуры, хранящей данные о программе. Обычно эти данные имеют древовидную структуру и представляются с помощью типов-сумм, в случае C# мы обычно имеем ввиду под этим некоторую иерархию типов, унаследованную от общего интерфейса.

Для обратной польской записи мы имеем необходимость завести как раз такую иерархию для типов операций. Создадим новый файл `IOperation.cs` и напишем там следующий код:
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
Заметим, что наш интерфейс наследуюется от `IEquatable<IOperation>`, это будет полезно для написания тестов. Перегрузка метода `ToString` поможет нам печатать содержимое операций в приятном виде.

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