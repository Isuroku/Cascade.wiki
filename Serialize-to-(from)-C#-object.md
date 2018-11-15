## Прямая (де)сериализация.

Если коротко, процесс десериализции проходит так: Текст превращается иерархическое дерево, потом создается объект заданного типа, и его поля заполняются значениями из дерева, где имена полей являются ключами дерева.

Так как создание сериализатора описано в ReadMe, перейдем к...

### Настройка полей типа объекта, который будем (де)сериализировать.

**Важное замечание:** тип объекта должен иметь конструктор по умолчанию.

[1. Какие поля и характеристики сохранять?](#11)

[2. Какие исключить определенные поля или характеристики из сериализации?](#12)

[3. Как задать имя, с которым сопоставляется поле?](#13)

<a name="11"></a>
**1. Какие поля и характеристики сохранять?**

За это отвечает атрибут класса CascadeObjectAttribute и его характеристика MemberSerialization.

```c#
public enum MemberSerialization
{
    OptOut, //(default) public fields and property
    OptIn, //only with CascadeProperty Attribute
    Fields, //only fields
    All //all
}
```
Например.
```c#
    //only public
    //equal with [CascadeObject(MemberSerialization.OptOut)]
    public class CTestBase
    {
        private float _base_float;
        private string _base_string;
        private ETestEnum _base_enum;

        public float BaseInt { get; set; } //this will be serialize
        public double? BaseNullable { get; set; } //this will be serialize

        public CTestBase() { }
    }

    [CascadeObject(MemberSerialization.Fields)]
    public class CTestBase
    {
        private float _base_float; //this will be serialize
        private string _base_string; //this will be serialize
        private ETestEnum _base_enum; //this will be serialize

        public float BaseInt { get; set; } 
        public double? BaseNullable { get; set; }

        public CTestBase() { }
    }

    [CascadeObject(MemberSerialization.OptIn)]
    public class CTestBase
    {
        [CascadeProperty]
        private float _base_float; //this will be serialize
        private string _base_string; 
        private ETestEnum _base_enum; 

        [CascadeProperty]
        public float BaseInt { get; set; } //this will be serialize
        public double? BaseNullable { get; set; }

        public CTestBase() { }
    }

    [CascadeObject(MemberSerialization.All)]
    public class CTestBase
    {
        private float _base_float; //this will be serialize
        private string _base_string; //this will be serialize
        private ETestEnum _base_enum; //this will be serialize

        public float BaseInt { get; set; } //this will be serialize
        public double? BaseNullable { get; set; } //this will be serialize

        public CTestBase() { }
    }

```
<a name="12"></a>
**2. Какие исключить определенные поля или характеристики из сериализации?**

Использованием атрибутов.
Пример
```c#
    [CascadeObject(MemberSerialization.All)]
    public class CTestBase
    {
        [NonSerialized]
        private float _base_float;
        [CascadeIgnore]
        private string _base_string;
        [CascadeProperty(Ignore = true)]
        private ETestEnum _base_enum;

        public float BaseInt { get; set; }
        public double? BaseNullable { get; set; }

        public CTestBase() { }
    }
```

<a name="13"></a>
**3. Как задать имя, с которым сопоставляется поле?**

По умолчанию, имя поля или характеристики преобразуется в такое же, но с убиранием знака подчеркивания '_' и последующей за ним заменой строчной буквы на заглавную.
Например:
 - "BaseInt" -> "BaseInt"
 - "_base_float" -> "BaseFloat"

Если же необходимо указать другое имя, то надо использовать аттрибут:
```c#
    [CascadeObject(MemberSerialization.All)]
    public class CTestBase
    {
        [CascadeProperty("FirstFloat")]
        private float _base_float; //field name in text -> FirstFloat
        private string _base_string;
        [CascadeProperty(Name = "SomeEnum")] //same way
        private ETestEnum _base_enum;

        public float BaseInt { get; set; }
        public double? BaseNullable { get; set; }

        public CTestBase() { }
    }
```
