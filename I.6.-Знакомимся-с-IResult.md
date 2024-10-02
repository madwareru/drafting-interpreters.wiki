### Настало время немного улучшить код интерпретатора. Новый тип Result

В прошлом разделе мы написали наш первый интерпретатор, но у него есть пара недостатков, которые можно было бы улучшить:

1. Мы использовали системные исключения языка C# для того, чтобы выяснить, какие исключительные ситуации могут возникнуть. Это привело к тому, что мы в том числе учитывали ошибки времени выполнения, не связанные с нашим языком самим по себе, а вызванные внешними факторами. Хотелось бы разделить эти два типа ошибок
1. Сигнатура метода Eval не говорит нам ничего о том, что может произойти во время работы очередной операции
1. Исключения имеют неявную, скрытую природу, и при дизайне системы достаточно сложно выяснить, какой набор исключительных ситуаций может возникнуть

Часть проблем можно было бы решить путём введения нашего собственного типа для исключений. Другую часть проблем они, к сожалению, не решают. В качестве альтернативы мы введём новый специальный тип данных Result. Данный тип нам понадобится в дальнейшем ещё не раз, так что имеет смысл добавить его в разделяемую библиотеку. Создадим новый проект разделяемой библиотеки. Я его у себя назвал `LanguageDevShared`. Так же создадим проект для юнит тестирования этой библиотеки. В моём случае она называется `LanguageDevSharedTests`. В проекте `LanguageDevShared` добавим новый файл `IResult.cs` со следующим содержимым:
```csharp
public interface IResult<T, TError>
{
    public class Ok : IResult<T, TError>
    {
        public readonly T Value;
        public Ok(T value) => Value = value;
    }
    public class Err : IResult<T, TError>
    {
        public readonly TError Error;
        public Err(TError error) => Error = error;
    }
}

public static class Result
{
    public static IResult<T, TError> Ok<T, TError>(T value) => new IResult<T, TError>.Ok(value);
    public static IResult<T, TError> Err<T, TError>(TError error) => new IResult<T, TError>.Err(error);
}
```

Как видим, наш новый тип очень похож по своему содержимому на тип операций языка для обратной польской записи, является интерфейсом с двумя наследниками. При этом смысл нашего типа такой: "результат может быть либо верным со значением типа T, либо ошибочным со значением типа TError". Дальнейшая работа с этим типом ведётся через оператор `switch` в таком ключе:

```csharp
switch(myResult)
{
    case IResult<int, MyError>.Ok ok:
        // делаем что-нибудь с ok.Value
        break;
    case IResult<int, MyEroor>.Err err:
        // делаем что-нибудь с err.Error
        break;
    default: 
        // Имеет смысл писать это для определения ситуации, 
        // где кто-то по ошибке решил реализовать интерфейс IResult для чего-то чуждого 
        throw new ArgumentOutOfRangeException();
}
```

Теперь подумаем, как надо поменять сигнатуру нашего метода Eval для его использования:
1. Вместо того, чтобы получать ссылку на стек и делать с ним что-то в режиме чёрного ящика, мы будем получать на вход стек и возвращать результат, который либо является "новым" стеком, либо является результатом с некой ошибкой
1. Нам нужно ввести новый тип для ошибки

### Тип Error

Наш новый тип для ошибок будет учитывать следующие ситуации:
1. На стеке недостаточно данных (требовалось X элементов, но по факту там их Y)
2. Произошло деление на ноль
3. Взять квадратный корень от отрицательного числа.

Создадим в проекте нашего интерпретатора новый файл `IError.cs` и оформим это там следующим образом:
```csharp
public interface IError
{
    public class NotEnoughOperandsOnAStack : IError
    {
        public readonly int Expected;
        public readonly int Fact;
        public NotEnoughOperandsOnAStack(int expected, int fact)
        {
            Expected = expected;
            Fact = fact;
        }
    }
    public class DivisionByZero : IError {}
    public class SqrtOfANegativeNumber : IError {}
}

public static class Error
{
    public static IError NotEnoughOperandsOnAStack(int expected, int fact)
        => new IError.NotEnoughOperandsOnAStack(expected, fact);
    public static readonly IError DivisionByZero = new IError.DivisionByZero();
    public static readonly IError SqrtOfANegativeNumber = new IError.SqrtOfANegativeNumber();
}
```

### Модифицируем метод Eval