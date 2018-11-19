## Прямая (де)сериализация.

Если коротко, процесс десериализции проходит так: Текст превращается иерархическое дерево, потом создается объект заданного типа, и его поля заполняются значениями из дерева, где имена полей являются ключами дерева.

Так как создание сериализатора описано в ReadMe, перейдем к...

### Настройка полей типа объекта, который будем (де)сериализировать.

**Важное замечание:** тип объекта должен иметь конструктор по умолчанию.

[1. Какие поля и характеристики сохранять?](#11)

[2. Какие исключить определенные поля или характеристики из сериализации?](#12)

[3. Как задать имя, с которым сопоставляется поле?](#13)

[4. Задание значения по умолчанию](#14)

[5. Собственный сериализатор для выбранного типа](#15)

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

<a name="14"></a>
**4. Задание значения по умолчанию**

Иногда значение параметра по умолчанию в нашем описании объекта отличается от того, что задается в С#. 

Предположим, что у нас такой тип описания объекта:
```c#
struct SAmmo
{
	public string Name;
	public int Count;
}
```

Count по умолчанию равен 0, и в каждом описании нам придется писать количество. Но что если, оно почти всегда (по умолчанию) равно 10.
Это можно указать в определении структуры и если нужно задать количество равное 10 - в описании ничего неписать вообще.

```c#
struct SAmmo
{
	public string Name;

	[DefaultValue(10)]
	//[CascadeProperty(Default = 10)] - alternative way
	public int Count;
}
```

После этого можно писать в файле Cascade:

```
Name: Pistol //Count will be 10
--
Name: Rifle //Count will be 10
--
Name: Gun
Count: 120 //Count will be 120
```

<a name="15"></a>
**5. Собственный сериализатор для выбранного типа**

Предположим, что у нас такой тип описания объекта:
```c#
struct STarget
{
	public string Name;
	public Vector3 Position; //Vector3 - Unity3D type
}
```
Это соотвествует такому формату файла в формате Cascade:

```
Name: PlayerPlace
Position:
	x: 125
	y: 543
	z: 34
```

А мы хотим иметь более компактный вид:
```
Name: PlayerPlace
Position: 125, 543, 34
```

Этого можно добиться если мы напишем свою сериализацию для типа Vector3, например, такую:

```c#
public class Vector3CscdConverter : CascadeConverter
{
    public bool CanConvert(Type objectType)
    {
        return objectType == typeof(Vector3);
    }

    public object ReadKey(IKey key, ILogPrinter inLogger)
    {
        if (key.GetValuesCount() != 3)
        {
            inLogger.LogError(string.Format("{0}: Key {1} cannot be converted (3 values required).", GetType().Name, key.GetPath()));
            return Vector3.zero;
        }

        string sx = key.GetValue(0).GetValueAsString();
        string sy = key.GetValue(1).GetValueAsString();
        string sz = key.GetValue(2).GetValueAsString();

        float x;
        float y;
        float z;

        if (!float.TryParse(sx, out x))
        {
            inLogger.LogError(string.Format("{0}: Key {1} cannot parse x: {2}!", GetType().Name, key.GetPath(), sx));
            return Vector3.zero;
        }

        if (!float.TryParse(sy, out y))
        {
            inLogger.LogError(string.Format("{0}: Key {1} cannot parse y: {2}!", GetType().Name, key.GetPath(), sy));
            return Vector3.zero;
        }

        if (!float.TryParse(sz, out z))
        {
            inLogger.LogError(string.Format("{0}: Key {1} cannot parse z: {2}!", GetType().Name, key.GetPath(), sz));
            return Vector3.zero;
        }

        return new Vector3(x, y, z);
    }

    public void WriteKey(IKey key, object instance, ILogPrinter inLogger)
    {
        Vector3 vector = (Vector3)instance;
        key.AddValue(vector.x);
        key.AddValue(vector.y);
        key.AddValue(vector.z);
    }
}
```

После этого применим этот конвертер в нашей структуре (и во всех остальных где есть Vector3):

```c#
struct STarget
{
	public string Name;

	[CascadeConverter(typeof(Vector3CscdConverter))]
	public Vector3 Position; //Vector3 - Unity3D type
}
```
