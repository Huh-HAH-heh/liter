# Урок 4. Делегаты, лямбда-выражения, LINQ и события

**Этап:** 4 — LINQ, делегаты и события  
**Уровень:** основы классов и ООП уже знакомы  
**Время:** 70–90 минут

## Цель

Научиться передавать поведение в методы через делегаты, записывать его лямбда-выражениями, обрабатывать последовательности с помощью LINQ и организовывать уведомления между объектами через события.

После урока нужно уметь:
- объяснить, что такое делегат и какую сигнатуру он описывает;
- различать Action, Func и Predicate;
- понимать лямбда-выражения и захват переменных;
- применять Where, Select, сортировку и операции проверки;
- отличать отложенное выполнение от немедленного;
- объявлять события, подписываться и отписываться.

---

## 1. Делегаты: передача поведения

**Делегат** — тип, описывающий допустимую сигнатуру вызываемых методов. Экземпляр делегата содержит ссылку на один или несколько методов, совместимых с этой сигнатурой.

    // Два параметра int, результат int.
    public delegate int MathOperation(int a, int b);

    static int Add(int a, int b) => a + b;
    static int Multiply(int a, int b) => a * b;

    MathOperation operation = Add;
    Console.WriteLine(operation(10, 20)); // 30

    operation = Multiply;
    Console.WriteLine(operation(10, 20)); // 200

Делегат позволяет передать метод в другой метод:

    static int Calculate(int a, int b, MathOperation operation)
    {
        return operation(a, b);
    }

    int sum = Calculate(10, 5, Add);
    int product = Calculate(10, 5, Multiply);

Calculate не обязан знать, какую операцию выполняет. Он зависит от контракта делегата.

### Многоадресные делегаты

Делегат может содержать список методов:

    static void First() => Console.WriteLine("First");
    static void Second() => Console.WriteLine("Second");

    Action action = First;
    action += Second;
    action(); // First, затем Second

Методы вызываются последовательно. Для многоадресного делегата с возвращаемым значением обычный вызов возвращает результат последнего метода. Поэтому многоадресные делегаты обычно используют для уведомлений, а не для сбора результатов.

---

## 2. Стандартные делегаты: Action, Func, Predicate

В большинстве прикладного кода собственный тип делегата создавать не требуется.

### Action

Action описывает метод без возвращаемого значения:

    Action<string> print = message => Console.WriteLine(message);
    print("Hello C#");

    Action<int, int> printSum = (a, b) => Console.WriteLine(a + b);
    printSum(10, 20);

Типовые параметры Action — типы входных параметров. Возвращаемого значения нет.

### Func

Func описывает метод с возвращаемым значением. **Последний типовой параметр — возвращаемый тип.**

    Func<int, int, int> add = (a, b) => a + b;
    int result = add(10, 20);

    Func<string, int> getLength = text => text.Length;

В Func<int, int, int> первые два int — параметры, последний — результат.

### Predicate

Predicate<T> принимает значение типа T и возвращает bool:

    Predicate<int> isPositive = number => number > 0;
    Console.WriteLine(isPositive(10));  // True
    Console.WriteLine(isPositive(-10)); // False

| Тип | Параметры | Результат |
|---|---|---|
| Action<T> | T | отсутствует |
| Func<T, TResult> | T | TResult |
| Predicate<T> | T | bool |

Predicate<T> и Func<T, bool> функционально похожи, но это разные типы делегатов.

---

## 3. Лямбда-выражения и захват переменных

Лямбда — компактная запись анонимной функции. Она часто используется там, где ожидается делегат:

    Func<int, int> square = number => number * number;
    Console.WriteLine(square(5)); // 25

Общая форма: (parameters) => expression.

Если нужно несколько инструкций, используются фигурные скобки:

    Func<int, int> calculateBonus = level =>
    {
        int bonus = level * 10;

        if (level > 5)
            bonus += 50;

        return bonus;
    };

Компилятор часто выводит типы параметров из контекста делегата.

### Closure — захват переменной

    int multiplier = 10;

    Func<int, int> multiply = number => number * multiplier;

    Console.WriteLine(multiply(5)); // 50

    multiplier = 20;
    Console.WriteLine(multiply(5)); // 100

Лямбда захватила переменную multiplier, а не зафиксировала её значение при создании. Поэтому последующее изменение переменной влияет на результат. Компилятор организует хранение захваченного состояния.

Захват удобен, но требует внимания: скрытое состояние может усложнить отладку и стать источником ошибок в асинхронном или многопоточном коде.

---

## 4. LINQ: запросы к последовательностям

**LINQ (Language Integrated Query)** — набор средств для запросов к источникам данных. Здесь рассматривается LINQ to Objects — работа с коллекциями в памяти.

    public class Unit
    {
        public string Name { get; set; } = "";
        public int Health { get; set; }
        public int Level { get; set; }
    }

    var units = new List<Unit>
    {
        new() { Name = "Soldier", Health = 100, Level = 3 },
        new() { Name = "Drone", Health = 40, Level = 5 },
        new() { Name = "Tank", Health = 300, Level = 2 },
        new() { Name = "Scout", Health = 60, Level = 7 }
    };

Без LINQ фильтрация обычно записывается циклом:

    var result = new List<Unit>();

    foreach (Unit unit in units)
    {
        if (unit.Level > 3)
            result.Add(unit);
    }

LINQ позволяет выразить ту же операцию декларативно:

    var result = units.Where(unit => unit.Level > 3);

Декларативный код описывает, **что** требуется получить, а не расписывает каждый шаг обхода.

### Where — фильтрация

    var healthyUnits = units.Where(unit => unit.Health >= 100);

    var strongUnits = units.Where(
        unit => unit.Level >= 5 && unit.Health > 50);

Предикат должен возвращать bool. Выражение unit => unit.Health не подходит, потому что Health имеет тип int.

### Select — проекция

Select преобразует каждый элемент:

    var names = units.Select(unit => unit.Name);

    var unitInfo = units.Select(unit => new
    {
        unit.Name,
        unit.Level,
        IsAlive = unit.Health > 0
    });

Второй пример создаёт последовательность объектов анонимного типа.

### Сортировка

    var ascending = units.OrderBy(unit => unit.Level);
    var descending = units.OrderByDescending(unit => unit.Level);

    var ordered = units
        .OrderBy(unit => unit.Level)
        .ThenBy(unit => unit.Health);

ThenBy добавляет вторичный критерий сортировки. Новый OrderBy начинает новую основную сортировку.

### Проверки и получение элементов

    bool hasStrong = units.Any(unit => unit.Health > 200);
    bool allAlive = units.All(unit => unit.Health > 0);

    int count = units.Count();
    int strongCount = units.Count(unit => unit.Health > 100);

    Unit? drone = units.FirstOrDefault(unit => unit.Name == "Drone");

- Any — есть ли хотя бы один подходящий элемент.
- All — удовлетворяют ли все элементы условию. Для пустой последовательности возвращает true.
- Count — количество элементов.
- First — первый элемент; для пустой последовательности выбрасывает исключение.
- FirstOrDefault — первый элемент или значение по умолчанию.
- Single — ожидает ровно один элемент.
- SingleOrDefault — допускает отсутствие элемента, но не несколько совпадений.

Используй Single, только если уникальность результата действительно гарантирована логикой.

Если исходная коллекция — List<T>, для её размера обычно достаточно свойства Count, а не LINQ-метода Count().

### GroupBy — группировка

    var groups = units.GroupBy(unit => unit.Level);

    foreach (var group in groups)
    {
        Console.WriteLine($"Level: {group.Key}");

        foreach (Unit unit in group)
            Console.WriteLine(unit.Name);
    }

Каждая группа имеет ключ Key и содержит элементы с этим ключом.

### Материализация: ToList и ToDictionary

    List<Unit> selected = units
        .Where(unit => unit.Health > 50)
        .ToList();

    Dictionary<string, Unit> byName = units
        .ToDictionary(unit => unit.Name);

ToList создаёт список с результатами запроса. ToDictionary строит словарь. Ключи должны быть уникальными: повторяющийся ключ приведёт к исключению.

---

## 5. Отложенное выполнение LINQ

Большинство операторов LINQ to Objects, возвращающих последовательность, используют отложенное выполнение.

    var numbers = new List<int> { 1, 2, 3, 4, 5 };

    var query = numbers.Where(number => number > 2);

    numbers.Add(6);

    foreach (int number in query)
        Console.WriteLine(number); // 3, 4, 5, 6

В момент создания query фильтрация не была выполнена. Она происходит при перечислении результата.

Для сравнения:

    var query = numbers.Where(number => number > 2); // отложено

    var result = numbers
        .Where(number => number > 2)
        .ToList(); // выполнено и сохранено в новый список

Повторное перечисление запроса может повторно выполнить фильтрацию:

    var query = numbers.Where(number => number > 2);

    int count = query.Count(); // перечисление
    foreach (int number in query) // ещё одно перечисление
        Console.WriteLine(number);

Если вычисление дорогое и результат нужно использовать несколько раз, можно материализовать его через ToList. Но не следует автоматически вызывать ToList после каждого запроса: это создаёт дополнительную коллекцию и расходует память.

---

## 6. События

События позволяют объекту сообщить подписчикам, что произошло действие или изменение состояния. Механизм событий в C# основан на делегатах.

    public class HealthComponent
    {
        public event Action<int>? HealthChanged;

        private int _health = 100;

        public void TakeDamage(int damage)
        {
            _health -= damage;
            HealthChanged?.Invoke(_health);
        }
    }

Подписка:

    var health = new HealthComponent();

    void OnHealthChanged(int currentHealth)
    {
        Console.WriteLine($"Health: {currentHealth}");
    }

    health.HealthChanged += OnHealthChanged;
    health.TakeDamage(30); // Health: 70

    health.HealthChanged -= OnHealthChanged; // отписка

Оператор ?.Invoke вызывает событие только в том случае, если на него есть подписчики.

Внешний код может подписываться и отписываться, но не может напрямую вызвать событие. Вызывать его может владелец — класс, в котором событие объявлено. Это защищает управление уведомлениями от внешнего вмешательства.

### Почему нужно отписываться

Издатель события хранит ссылки на обработчики. Если долгоживущий объект подписан на короткоживущий объект, последний может оставаться достижимым через эту подписку. Это способно привести к неожиданным вызовам и удержанию объектов в памяти.

Особенно внимательно управляй подписками в UI, игровых объектах и долгоживущих менеджерах.

### EventHandler и EventArgs

В .NET распространён стандартный шаблон событий:

    public sealed class HealthChangedEventArgs : EventArgs
    {
        public int CurrentHealth { get; }

        public HealthChangedEventArgs(int currentHealth)
            => CurrentHealth = currentHealth;
    }

    public class HealthComponent
    {
        public event EventHandler<HealthChangedEventArgs>? HealthChanged;

        private int _health = 100;

        public void TakeDamage(int damage)
        {
            _health -= damage;

            HealthChanged?.Invoke(
                this,
                new HealthChangedEventArgs(_health));
        }
    }

Обработчик получает отправителя и данные события:

    health.HealthChanged += (sender, args) =>
    {
        Console.WriteLine(args.CurrentHealth);
    };

---

## 7. Типичные ошибки

| Ошибка | Причина |
|---|---|
| Использовать Action, когда нужен результат | Action ничего не возвращает |
| Неверно читать Func<T1, T2> | Последний типовой параметр — возвращаемый тип |
| Передать int в условие Where | Предикат должен вернуть bool |
| Не учитывать повторное перечисление | Отложенный запрос может вычисляться повторно |
| Вызвать First для пустой последовательности | Будет исключение |
| Создать словарь с повторяющимися ключами | Ключи словаря уникальны |
| Не отписаться от долгоживущего издателя | Подписка удерживает ссылку на обработчик |
| Использовать LINQ в каждом горячем цикле | Возможны дополнительные расходы на делегаты, перечислители и промежуточные объекты |

LINQ не гарантированно быстрее обычного цикла. Он часто повышает выразительность и читаемость, но для горячих участков игрового цикла выбор нужно подтверждать измерениями. Не оптимизируй наугад — сначала профилируй.

---

# Практическая работа

Создай отдельное консольное приложение LinqLab. Не добавляй решение в большой проект: задача должна проверять именно понимание материала.

## Задание A. Делегаты

Используй класс:

    public class Unit
    {
        public string Name { get; set; } = "";
        public int Health { get; set; }
        public int Damage { get; set; }
        public int Level { get; set; }
    }

Создай список минимум из пяти юнитов и реализуй:

1. Action<Unit> для вывода информации о юните.
2. Func<Unit, int> для вычисления эффективной силы (самостоятельно определи и объясни формулу).
3. Predicate<Unit> для проверки, жив ли юнит.

## Задание B. LINQ

Для списка юнитов:

1. Получи юнитов с Health > 50.
2. Выбери только их имена.
3. Отсортируй по Damage по убыванию.
4. Найди юнитов с Level >= 5 и Health > 0.
5. Проверь, есть ли юнит с Damage > 100.
6. Проверь, все ли юниты живы.
7. Получи самого сильного по Damage юнита.
8. Сгруппируй юнитов по уровню.
9. Создай словарь: имя → здоровье.

Для пустых последовательностей и возможных повторяющихся имён продумай корректное поведение.

## Задание C. Отложенное выполнение

1. Создай List<int>.
2. Создай запрос через Where.
3. До перечисления добавь в исходный список новое значение.
4. Перечисли запрос.
5. Материализуй запрос через ToList.
6. Измени исходный список ещё раз.
7. Выведи материализованный результат.

Объясни, почему материализованный результат не меняется вслед за исходной коллекцией.

## Задание D. События

Создай HealthComponent:

- здоровье начинается со 100;
- есть событие HealthChanged;
- метод TakeDamage(int damage) изменяет здоровье;
- при здоровье меньше или равном нулю событие Died уведомляет подписчиков о смерти;
- обработчик выводит сообщение о смерти;
- продемонстрируй подписку и отписку.

Продумай, что должно произойти при повторном вызове TakeDamage после смерти, и объясни принятое решение.

## Задание E. Объяснение

Ответь своими словами:

1. Почему Where принимает делегат?
2. Чем Func<T, bool> отличается от Predicate<T>?
3. Почему event безопаснее публичного поля делегата?
4. Когда LINQ может быть не лучшим выбором?
5. Почему повторное перечисление IEnumerable<T> может быть нежелательным?

---

## Критерии проверки

- [ ] Использованы Action, Func и Predicate.
- [ ] Реализованы Where, Select и сортировка.
- [ ] Использованы Any, All, FirstOrDefault и GroupBy.
- [ ] Создан Dictionary с корректной обработкой уникальности ключей.
- [ ] Продемонстрированы отложенное выполнение и материализация.
- [ ] Реализовано событие HealthChanged.
- [ ] Реализовано событие Died.
- [ ] Продемонстрированы подписка и отписка.
- [ ] Ученик может объяснить решения и граничные случаи.

Практика не считается выполненной только по факту наличия кода. Решение нужно проверить: корректность, пустые коллекции, дублирующиеся ключи, повторные уведомления, читаемость и понимание механики.

## Контрольные вопросы

1. Что такое делегат и что именно он описывает?
2. Как читать тип Func<int, string>?
3. Чем Where отличается от Select?
4. Когда выполняется запрос Where?
5. Что произойдёт при повторном ключе в ToDictionary?
6. Кто имеет право вызывать событие?

---

## Итог

Делегаты позволяют передавать поведение, лямбда-выражения компактно задают это поведение, LINQ использует его для запросов к последовательностям, а события обеспечивают уведомление подписчиков без необходимости жёстко связывать издателя с конкретными объектами.

**Следующая тема курса:** исключения, работа с файлами и JSON-сериализация.
