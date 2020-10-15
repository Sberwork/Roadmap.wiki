# Тесты

## 1. Что такое ООП?

* Инкапсуляция – это свойство системы, позволяющее объединить данные и методы, работающие с ними, в классе и скрыть детали_
реализации от пользователя._

* Наследование – это свойство системы, позволяющее описать новый класс на основе уже существующего с частично или полностью заимствующейся функциональностью. _

* Абстрагирование – это способ выделить набор значимых характеристик объекта, исключая из рассмотрения незначимые. Соответственно, абстракция – это набор всех таких характеристик._

* Полиморфизм – это свойство системы использовать объекты с одинаковым интерфейсом без информации о типе и внутренней структуре объекта._

[Хабр](https://habr.com/ru/post/87119/)_


***


## 2. Параллельное выполнение? многозадачности, или параллельнъих вычислений?

В прошлом распараллеливание требовало управления потоками и взаимоблокировками на низком уровне. Visual Studio и .NET Framework обеспечивают расширенную поддержку параллельного программирования, предоставляя среду выполнения, типы библиотек классов и средства диагностики. Эти возможности, которые впервые появились в .NET Framework 4, упрощают параллельную разработку. Это позволяет разработчикам писать эффективный, детализированный и масштабируемый параллельный код с помощью естественных выразительных средств без необходимости непосредственной работы с потоками или пулом потоков.

## 3. Обработка исключений: борьба с ошибками

Стоит отметить, что обработка исключений не является особенностью объектно-ори­ ентированного языка, хотя в этих языках исключение обычно представлено объектом. Такой механизм существовал и до возникновения объектно-ориентированного про­ граммирования.
В .NET исключение — это объект, наследуемый от класса System.Exception. Исключение создается из области кода, где произошла проблема. Исключение передается вверх по стеку до тех пор, пока его не обработает приложение либо программа не завершится.
https://docs.microsoft.com/ru-ru/dotnet/standard/exceptions/

## 4. Создание и время жизни объектов: Где хранятся данные объекта и как определяется время его жизни? 

Программистам на C# никогда не приходится непосредственно удалять управляемый объект из памяти (в языке C# нет даже ключевого слова вроде delete). Вместо этого объекты .NET размещаются в области памяти, которая называется управляемой кучей (managed heap), откуда они автоматически удаляются сборщиком мусора, когда наступает "определенный момент в будущем".
[link1](https://professorweb.ru/my/csharp/charp_theory/level13/13_1.php)

Давайте проясним различие между классами, объектами и ссылками. Вспомните, что класс представляет собой ни что иное, как схему, которая описывает то, каким образом экземпляр данного типа должен выглядеть и вести себя в памяти.
Сборщик мусора .NET Framework управляет выделением и освобождением памяти для приложения. Для оптимизации производительности сборщика мусора управляемая куча делится на три поколения: 0, 1 и 2. Сборщик мусора среды выполнения хранит новые объекты в поколении 0. Уровень объектов, оставшихся после сборок мусора, повышается, и они сохраняются в поколениях 1 и 2.
[link2](https://docs.microsoft.com/ru-ru/visualstudio/profiling/object-lifetime-view?view=vs-2017)

## 5. Что такое нисходящее преобразование?
 Задача решается тем же преобразованием типов, но на этот раз тип изменяется не по восходящей линии (от частного к общему), а по нисходящей (от общего к частному).

Нисходящие преобразования. Downcasting
Но кроме восходящих преобразований от производного к базовому типу есть нисходящие преобразования или downcasting - от базового типа к производному. Например, в следующем коде переменная person хранит ссылку на объект Employee:

[Downcasting](https://metanit.com/sharp/tutorial/3.11.php)

## 6.Контейнеры

Контейнеры — это объекты, которые инкапсулируют и отправляют ноль или более компонентов. В этом контексте включение подразумевает логическую вложенность, а не визуальное вложение. Компоненты и контейнеры можно использовать в различных сценариях, включая сценарии, которые являются визуальными, а не визуальными.
Компоненты в контейнере отправляются в виде первого списка, который также определяет порядок компонентов в контейнере. Добавленные компоненты добавляются в конец списка.

[containers](https://docs.microsoft.com/ru-ru/dotnet/api/system.componentmodel.container?view=netcore-3.1)

## 7. Однокорневая иерархия

Вскоре после появления С++ стал активно обсуждаться вопрос —должны ли все клас­ сы обязательно наследовать от единого базового класса? BJava (как практически во всех других ООП-языках, кроме С++) на этот вопрос был дан положительный ответ. В основе всей иерархии типов лежит единый базовый класс Object. Оказалось, что однокорневая иерархия имеет множество преимуществ.
Все объекты из однокорневой иерархии гарантированно обладают некоторой общей функциональностью. Вы знаете, что с любым объектом в системе можно провести определенные основные операции. Все объекты легко создаются в динамической «куче», а передача аргументов сильно упрощается.

## 8 Что такое Полиморфизм?

Полиморфизм часто называется третьим столпом объектно-ориентированного программирования после инкапсуляции и наследования. Полиморфизм — слово греческого происхождения, означающее "многообразие форм" и имеющее несколько аспектов.
Во время выполнения объекты производного класса могут обрабатываться как объекты базового класса в таких местах, как параметры метода и коллекции или массивы. Когда возникает полиморфизм, объявленный тип объекта перестает соответствовать своему типу во время выполнения.
Базовые классы могут определять и реализовывать виртуальные методы, а производные классы — переопределять их, т. е. предоставлять свое собственное определение и реализацию. Во время выполнения, когда клиент вызывает метод, CLR выполняет поиск типа объекта во время выполнения и вызывает перезапись виртуального метода. В исходном коде можно вызвать метод в базовом классе и обеспечить выполнение версии метода, относящейся к производному классу.

В C# каждый тип является полиморфным, так как все типы, включая пользовательские, наследуют Object.


[Полиморфизм ](https://docs.microsoft.com/ru-ru/dotnet/csharp/programming-guide/classes-and-structs/polymorphism)

## 
9. Как ООП решает бизнес-задачи?

* Развитие абстракции
 Объектный подход делает шаг вперед, предоставляя программисту средства для пред­ ставления задачи в ее пространстве. 
- Все является объектом. Представляйте себе объект как усовершенствованную переменную; он хранит данные, но к нему можно «обращаться с запросами», при­ казывая объекту выполнить операции над собой. 
- Программа —это набор объектов, указывающих друг другу, что делать, посред­ ством сообщений. 
- Каждый объект имеет собственную «память», состоящую из других объектов.
- У каждого объекта есть тип. «Какие сообщения можно объекту посылать?»
- Все объекты определенного типа могут получать одинаковые сообщения.Взаимозаменяемость представляет одно из самых мощных понятий ООП.
Суть сказанного в том, что объект может иметь в своем распоряжении внутренние данные (которые и есть состояние объекта), методы (которые определяют поведение), и каждый объект можно уникальным образом отличить от любого другого объекта — говоря более конкретно, каждый объект обладает уникальным адресом в памяти.

* Объект обладает интерфейсом.
Каждый объект умеет выполнять только определенный круг запросов. Запросы, которые вы можете посылать объекту, определяются его интерфейсом, причем интерфейс объекта определяется его типом. Простейшим примером может стать электрическая лампочка:
Диаграмма, показанная выше, следует формату UML (Unified Modeling Language).

* Объект предоставляет услуги
Представление объекта в качестве поставщика услуг обладает дополнительным пре­ имуществом: оно помогает улучшить связуемостъ (cohesiveness) объекта. Хорошая связуемостъ —важнейшее качество программного продукта: она означает, что раз­ личные аспекты программного компонента (такого, как объект, хотя сказанное также может относиться к методу или к библиотеке объектов) хорошо «стыкуются» друг с другом.

* Скрытая реализация
Таким образом, первой причиной для ограничения доступа является необходимость уберечь «хрупкие» детали от программиста-клиента —части внутренней «кухни», не являющиеся составляющими интерфейса, при помощи которого пользователи решают свои задачи. На самом деле это полезно и пользователям —они сразу увидят, что для них важно, а на что можно не обращать внимания.

* Повторное использование реализации
Так как мы составляем новый класс из уже существующих классов, этот способ называется композицией (если композиция выполняется динамически, она обычно именуется агрегированием).

* Наследование
Гораздо рациональнее взять готовый класс, «клонировать» его, а затем внести добавления и обновления в полученном клоне. Это именно то, что вы получаете в результате наследования, с одним исключением —если изначальный класс (называемый также базовым классом, суперклассом илкродитель- ским классом) изменяется, то все изменения отражаются и на его «клоне» (называемом производным классом,унаследованным классом, субклас.сом или дочерним классом).

*  Отношение «является» в сравнении с «похоже»
 новый тип содержит интерфейс старого типа, но также включает в себя н новые методы, и нельзя сказать, что эти типы абсолютно одинаковы. 
Обогреватель «похож на» кондиционер, но он способен и на большее. 

*  Взаимозаменяемые объекты и полиморфизм

Для решения этой задачи языки объектно-ориентированного программирования ис­ пользуют концепцию позднего связывания. 

В этом все дело —когда посылается сообщение, программист и не хочет знать, какой код выполняется; метод прорисовки с одинаковым успехом может применяться и к окружности, и к прямоугольнику, и к треугольнику, а объект выполнит верный код, зависящий от его характерного типа.

## 10. Why did we declare the method as public, and not static, like in the examples from the C# Methods Chapter?

The reason is simple: a static method can be accessed without creating an object of the class, while public methods can only be accessed by objects.

Почему мы объявили метод public , а не статичным, как в примерах из главы методы C#?

Причина проста: статический метод может быть доступен без создания объекта класса, в то время как public методы могут быть доступны только объектам.

https://www.w3schools.com/cs/cs_oop.asp

Review the materials at https://www.w3schools.com/asp/ado_ref_command.asp

## 11. C# Why Access Modifiers?

To control the visibility of class members (the security level of each individual class and class member).

To achieve "Encapsulation" - which is the process of making sure that "sensitive" data is hidden from users. This is done by declaring fields as private. You will learn more about this in the next chapter.

Note: By default, all members of a class are private if you don't specify an access modifier:

```
Example
class Car
{
  string model;  // private
  string year;   // private
}
```

C# has the following access modifiers:

Modifier	Description

* - public	The code is accessible for all classes
* - private	The code is only accessible within the same class
* - protected	The code is accessible within the same class, or in a class that is inherited from that class. You will learn more about inheritance in a later chapter
* - internal	The code is only accessible within its own assembly, but not from another assembly. You will learn more about this in a later chapter
There's also two combinations: protected internal and private protected.

> car.cs
```
using System;

namespace MyApplication
{
  class Car
  {
    private string model = "Mustang";
  }
}
```
> program.cs
```
using System;

namespace MyApplication
{
  class Program
  {
    static void Main(string[] args)
    {
      Car myObj = new Car();
      Console.WriteLine(myObj.model);
    }
  }
}
```

_'Car.model' is inaccessible due to its protection level
The field 'Car.model' is assigned but its value is never used_
***

## 12. Why Encapsulation?

Смысл инкапсуляции заключается в том, чтобы убедиться, что "конфиденциальные" данные скрыты от пользователей. 
Чтобы достичь этого, вы должны:

* объявите поля/переменные как private-частные
* предоставьте public-публичные методы get и set через свойства для доступа и обновления значения private field - частного поля

Better control of class members (reduce the possibility of yourself (or others) to mess up the code)

Fields can be made read-only (if you only use the get method), or write-only (if you only use the set method)

Flexible: the programmer can change one part of the code without affecting other parts

Increased security of data

> Person.cs

```
using System;

namespace MyApplication
{
  class Person
  {
    private string name;  // field
    public string Name    // property
    {
      get { return name; }
      set { name = value; }
    }  
  }
}
---------------------------
using System;

namespace MyApplication
{
  class Person
  {
    public string Name    // property
    { get; set; }  
  }
}
---------------------------
```

> program.cs
```

using System;

namespace MyApplication
{
  class Program
  {
  
    static void Main(string[] args)
    {
      Person myObj = new Person();
      myObj.Name = "Liam";
      Console.WriteLine(myObj.Name);
    }
  }
}

```

## 12. Зачем И Когда Использовать "Наследование"?

- Это полезно для повторного использования кода: повторное использование полей и методов существующего класса при создании нового класса.

Совет: также взгляните на следующую главу, полиморфизм, в которой используются унаследованные методы для выполнения различных задач.

В C# можно наследовать поля и методы от одного класса к другому. Мы группируем "концепцию наследования" в две категории:

Производный класс (дочерний) - класс, который наследуется от другого класса
Базовый класс (родительский) - класс, наследуемый от
Чтобы наследовать от класса, используйте символ:.

В приведенном ниже примере класс Car (дочерний) наследует поля и методы от класса Vehicle (родительского):



```
> Vehicle.cs

using System;

namespace MyApplication
{
  class Vehicle  // Base class
  {
    public string brand = "Ford";  // Vehicle field
    public void honk()             // Vehicle method 
    {
      Console.WriteLine("Tuut, tuut!");
    }
  }
}

---------------------
> Car.cs

using System;

namespace MyApplication
{
  class Car : Vehicle  // Derived class
  {
    public string modelName = "Mustang";  // Car field
  }
}

---------------------
> Program.cs
using System;

namespace MyApplication
{
  class Program
  { 
    static void Main(string[] args)
    {
      // Create a myCar object
      Car myCar = new Car();

      // Call the honk() method (From the Vehicle class) on the myCar object
      myCar.honk();

      // Display the value of the brand field (from the Vehicle class) and the value of the modelName from the Car class
      Console.WriteLine(myCar.brand + " " + myCar.modelName);
    }
  }
}
-----------------
>> Result:
`_Tuut, tuut!_` 
`_Ford Mustang_`
```

## 13. Зачем и когда использовать понятия "наследование" и "полиморфизм"?

- Это полезно для повторного использования кода: повторное использование полей и методов существующего класса при создании нового класса. 

Compare these 2 examples: 
```
> Program.cs
using System;

namespace MyApplication
{
  class Animal  // Base class (parent) 
  {
    public void animalSound()
    {
      Console.WriteLine("The animal makes a sound");
    }
  }

  class Pig : Animal  // Derived class (child) 
  {
    public void animalSound()
    {
      Console.WriteLine("The pig says: wee wee");
    }
  }

  class Dog : Animal  // Derived class (child) 
  {
    public void animalSound()
    {
      Console.WriteLine("The dog says: bow wow");
    }
  }

  class Program
  {
    static void Main(string[] args)
    {
      Animal myAnimal = new Animal();  // Create a Animal object
      Animal myPig = new Pig();  // Create a Pig object
      Animal myDog = new Dog();  // Create a Dog object
      
      myAnimal.animalSound();
      myPig.animalSound();
      myDog.animalSound();
    }
  }
}
>> Result: 
The animal makes a sound
The animal makes a sound
The animal makes a sound
------------------

 

using System;

namespace MyApplication
{
  class Animal  // Base class (parent) 
  {
    public virtual void animalSound()
    {
      Console.WriteLine("The animal makes a sound");
    }
  }

  class Pig : Animal  // Derived class (child) 
  {
    public override void animalSound()
    {
      Console.WriteLine("The pig says: wee wee");
    }
  }

  class Dog : Animal  // Derived class (child) 
  {
    public override void animalSound()
    {
      Console.WriteLine("The dog says: bow wow");
    }
  }

  class Program
  {
    static void Main(string[] args)
    {
      Animal myAnimal = new Animal();  // Create a Animal object
      Animal myPig = new Pig();  // Create a Pig object
      Animal myDog = new Dog();  // Create a Dog object
      
      myAnimal.animalSound();
      myPig.animalSound();
      myDog.animalSound();
    }
  }
}

>> Result:
The animal makes a sound
The pig says: wee wee
The dog says: bow wow
```

## 14. Зачем и когда использовать абстрактные классы и методы?

Для достижения безопасности - скрыть определенные детали и показать только важные детали объекта.

Примечание: абстракция также может быть достигнута с помощью интерфейсов, о которых вы узнаете больше в следующей главе.
```
abstract class Animal 
{
  public abstract void animalSound();
  public void sleep() 
  {
    Console.WriteLine("Zzz");
  }
}
 
 
`From the example above, it is not possible to create an object of the Animal class:`
>> Result:
`Animal myObj = new Animal(); // Will generate an error (Cannot create an instance of the abstract class or interface 'Animal')`
``` 
Чтобы получить доступ к абстрактному классу, он должен быть унаследован от другого класса. Давайте преобразуем класс животных, который мы использовали в главе полиморфизма, в абстрактный класс.
```
> Program.cs
using System;

namespace MyApplication
{
  // Abstract class
  abstract class Animal
  {
    // Abstract method (does not have a body)
    public abstract void animalSound();
    // Regular method
    public void sleep()
    {
      Console.WriteLine("Zzz");
    }
  }
  
  // Derived class (inherit from Animal)
  class Pig : Animal
  {
    public override void animalSound()
    {
      // The body of animalSound() is provided here
      Console.WriteLine("The pig says: wee wee");
    }
  }

  class Program
  {
    static void Main(string[] args)
    {
      Pig myPig = new Pig();  // Create a Pig object
      myPig.animalSound();
      myPig.sleep();
    }
  }
}

>>> Result:
The pig says: wee wee
Zzz
```

## 15. Зачем И Когда Использовать Интерфейсы?
1.  Для достижения безопасности - скрыть определенные детали и показать только важные детали объекта (интерфейса).

2. C# не поддерживает "множественное наследование" (класс может наследовать только от одного базового класса). Однако это может быть достигнуто с помощью интерфейсов, поскольку класс может реализовать несколько интерфейсов. Примечание: чтобы реализовать несколько интерфейсов, разделите их запятой (см. пример ниже).

Другой способ достижения абстракции в C# - это использование интерфейсов.

Интерфейс-это полностью "абстрактный класс", который может содержать только абстрактные методы и свойства (с пустыми телами):

```

using System;

namespace MyApplication
{
  interface IFirstInterface
  {
    void myMethod(); // interface method
  }

  interface ISecondInterface
  {
    void myOtherMethod(); // interface method
  }

  // Implement multiple interfaces
  class DemoClass : IFirstInterface, ISecondInterface
  {
    public void myMethod()
    {
      Console.WriteLine("Some text..");
    }
    public void myOtherMethod()
    {
      Console.WriteLine("Some other text...");
    }
  }

  class Program
  {
    static void Main(string[] args)
    {
      DemoClass myObj = new DemoClass();
      myObj.myMethod();
      myObj.myOtherMethod();
    }
  }
}

>>Result:
The pig says: wee wee
```
Примечания по интерфейсам:

Как и абстрактные классы, интерфейсы не могут использоваться для создания объектов (в приведенном выше примере невозможно создать объект "IAnimal" в классе программы)
Интерфейсные методы не имеют тела - тело предоставляется классом "implement
При реализации интерфейса необходимо переопределить все его методы
Интерфейсы могут содержать свойства и методы, но не поля/переменные
Элементы интерфейса по умолчанию являются абстрактными и общедоступными
Интерфейс не может содержать конструктор (так как он не может быть использован для создания объектов)

## 16. Зачем И Когда Использовать Перечисления?

Используйте перечисления, когда у вас есть значения, которые, как вы знаете, не изменятся, например, дни месяца, дни, цвета, колода карт и т. д.

Перечисления C# 
Перечисление-это специальный "класс", представляющий группу констант (неизменяемых/доступных только для чтения переменных).

Чтобы создать перечисление, используйте ключевое слово enum (вместо class или interface) и разделите элементы перечисления запятой:

Enum-это сокращение от "перечислений", что означает "специально перечисленные".

```
Program.cs 

using System;

namespace MyApplication
{
  class Program
  {
    enum Months
    {
      January,    // 0
      February,   // 1
      March,      // 2
      April,      // 3
      May,        // 4
      June,       // 5
      July        // 6
    }
    static void Main(string[] args)
    {
      int myNum = (int) Months.April;
      Console.WriteLine(myNum);
    }
  }
}

> Result:
3
```

## 16. Файлы C#

[Работа с файлами](https://docs.microsoft.com/en-us/dotnet/api/system.io.file?view=netframework-4.8)

Класс файла из системы.Пространство имен IO, позволяющее нам работать с файлами:

```
Program.cs 

using System;
using System.IO;  // include the System.IO namespace

namespace MyApplication
{
  class Program
  {
    static void Main(string[] args)
    {
      string writeText = "Hello World!";  // Create a text string
      File.WriteAllText("filename.txt", writeText);  // Create a file and write the contents of writeText to it

      string readText = File.ReadAllText("filename.txt"); // Read the contents of the file
      Console.WriteLine(readText); // Output the content
    }
  }
}
>> Result: Result:
Hello World!
```

## 17. Исключения C# - Try..Catch

```
Result Size: 1294 x 1125
Program.cs 

using System;

namespace MyApplication
{
  class Program
  {
    static void Main(string[] args)
    {
      try
      {
        int[] myNumbers = {1, 2, 3};
        Console.WriteLine(myNumbers[10]);
      }
      catch (Exception e)
      {
        Console.WriteLine(e.Message);
      }    
    }
  }
}
>> Result:
Index was outside the bounds of the array.
```

## 17. Понятие композиции, агрегации объектов?

Aggregation vs Composition

1. Dependency: Aggregation implies a relationship where the child can exist independently of the parent. For example, Bank and Employee, delete the Bank and the Employee still exist. whereas Composition implies a relationship where the child cannot exist independent of the parent. Example: Human and heart, heart don’t exist separate to a Human
2. Type of Relationship: Aggregation relation is “has-a” and composition is “part-of” relation.
3. Type of association: Composition is a strong Association whereas Aggregation is a weak Association.

```
Агрегация против состава

1. Зависимость: агрегация подразумевает отношения, в которых ребенок может существовать независимо от родителя. Например, банк и сотрудник, удалите банк и сотрудник все еще существуют. в то время как композиция подразумевает отношения, в которых ребенок не может существовать независимо от родителя. Пример: Человек и сердце, сердце не существует отдельно от человека
2. тип отношения: отношение агрегации-это отношение “имеет-а”, а композиция-это отношение “часть".
3. Тип ассоциации: композиция-это сильная ассоциация, тогда как агрегация-это слабая ассоциация.
```
https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/

https://www.geeksforgeeks.org/association-composition-aggregation-java/

## 18. Какие Основы паттернов проектирования знаете?

Порождающие паттерны

Порождающие паттерны — это паттерны, которые абстрагируют процесс инстанцирования или, иными словами, процесс порождения классов и объектов. Среди них выделяются следующие:

* Абстрактная фабрика (Abstract Factory)

* Строитель (Builder)

* Фабричный метод (Factory Method)

* Прототип (Prototype)

* Одиночка (Singleton)

Другая группа паттернов - структурные паттерны - рассматривает, как классы и объекты образуют более крупные структуры - более сложные по характеру классы и объекты. К таким шаблонам относятся:

* Адаптер (Adapter)

* Мост (Bridge)

* Компоновщик (Composite)

* Декоратор (Decorator)

* Фасад (Facade)

* Приспособленец (Flyweight)

* Заместитель (Proxy)

Третья группа паттернов называются поведенческими - они определяют алгоритмы и взаимодействие между классами и объектами, то есть их поведение. Среди подобных шаблонов можно выделить следующие:

* Цепочка обязанностей (Chain of responsibility)

* Команда (Command)

* Интерпретатор (Interpreter)

* Итератор (Iterator)

* Посредник (Mediator)

* Хранитель (Memento)

* Наблюдатель (Observer)

* Состояние (State)

* Стратегия (Strategy)

* Шаблонный метод (Template method)

* Посетитель (Visitor)

Существуют и другие классификации паттернов в зависимости от того, относится паттерн к **классам** или **объектам**.

И в конечном счете надо придерживаться принципа KISS (Keep It Simple, Stupid) - сохранять код программы по возможности простым и ясным. Ведь смысл паттернов не в усложнении кода программы, а наоборот в его упрощении.

[Metanit](https://metanit.com/sharp/patterns/1.1.php)

## 19. Основные паттерны: factory?

Определяет интерфейс для создания объектов, при этом выбранный класс инстанцируется подклассами.

Фабричный метод (Factory Method) - это паттерн, который определяет интерфейс для создания объектов некоторого класса, но непосредственное решение о том, объект какого класса создавать происходит в подклассах. То есть паттерн предполагает, что базовый класс делегирует создание объектов классам-наследникам.

https://metanit.com/sharp/patterns/2.1.php

## 20. Основные паттерны: singleton?

Гарантирует, что некоторый класс может иметь только один экземпляр, и предоставляет глобальную точку доступа к нему.

Одиночка (Singleton, Синглтон) - порождающий паттерн, который гарантирует, что для определенного класса будет создан только один объект, а также предоставит к этому объекту точку доступа.

Когда надо использовать Синглтон? Когда необходимо, чтобы для класса существовал только один экземпляр

Синглтон позволяет создать объект только при его необходимости. Если объект не нужен, то он не будет создан. В этом отличие синглтона от глобальных переменных.

https://metanit.com/sharp/patterns/2.3.php

## 21. Основные паттерны: decorator?

Динамически возлагает на объект новые функции. Декораторы применяются для расширения имеющейся функциональности и являются гибкой альтернативой порождению подклассов.

Декоратор (Decorator) представляет структурный шаблон проектирования, который позволяет динамически подключать к объекту дополнительную функциональность.

Для определения нового функционала в классах нередко используется наследование. Декораторы же предоставляет наследованию более гибкую альтернативу, поскольку позволяют динамически в процессе выполнения определять новые возможности у объектов.

Когда следует использовать декораторы?

Когда надо динамически добавлять к объекту новые функциональные возможности. При этом данные возможности могут быть сняты с объекта.

https://metanit.com/sharp/patterns/4.1.php

## 22. Which resource is best to understand the patterns visually and by tests?

https://refactoring.guru/ru/design-patterns/singleton/csharp/example#example-0--Program-cs

https://github.com/RefactoringGuru/design-patterns-csharp/blob/master/Singleton.Conceptual/ThreadSafe/Program.cs

https://www.onlinegdb.com/online_c_compiler

http://www.w3sdesign.com/#gf

## 23. Write simple calculator app using Class in c# and explain step by step.

https://docs.microsoft.com/ru-ru/visualstudio/get-started/csharp/tutorial-console?view=vs-2019

https://vscode.ru/prog-lessons/kalkulyator-na-c-sharp-oop.html

http://evilcoderr.blogspot.com/2013/03/command-c.html

http://sources.codenet.ru/download/5201/4753_Calculator_v_1_0.html


## 24. Вопрос 1
Вопрос 1
`Какие преобразования типов НЕ выполняются автоматически (возможно, несколько вариантов):`

`Из int в short`

`Из short в int`

`Из bool в string`

`Из byte в float`

***

> Ответ
> Автоматически не выполняются следующие преобразования:

> Из int в short

> Из bool в string
***
```
C# Type Casting
Type casting is when you assign a value of one data type to another type.

In C#, there are two types of casting:

Implicit Casting (automatically) - converting a smaller type to a larger type size
char -> int -> long -> float -> double -> String -> Boolean

Explicit Casting (manually) - converting a larger type to a smaller size type
Boolean (true or false) -> String (collection of characters) -> double -> float -> long -> int -> char
```

## 25. Вопрос 2
Для чего нужен оператор checked?

> Ответ
> При применении к операции преобразования типов оператор checked позволяет сгенерировать исключение при переполнении разрядности типа.

> Ответ
> Ключевое слово checked используется для явного включения проверки переполнения при выполнении арифметических операций и преобразований с данными целого типа.
> При применении к операции преобразования типов оператор checked позволяет сгенерировать исключение при переполнении разрядности типа.
> https://docs.microsoft.com/ru-ru/dotnet/csharp/language-reference/keywords/checked