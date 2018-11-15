# Как использовать библиотеку в коде на языке C#

Есть два варианта использования:
* прямая сериализация/десериализация текста в объект C#.
* получение иерархического дерева написанных в тексте значений (Key->Values; Key->Child Keys).

## Прямая (де)сериализация.

Если коротко, процесс десериализции проходит так: Текст превращается иерархическое дерево, потом создается объект заданного типа, и его поля заполняются значениями из дерева, где имена полей являются ключами дерева.

Так как создание сериализатора описано в ReadMe, перейдем к...

### Настройка полей типа объекта, который будем (де)сериализировать.

**Важное замечание:** тип объекта должен иметь конструктор по умолчанию.

1. Какие поля и характеристики сохранять?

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

        public float BaseInt { get; set; } //this
        public double? BaseNullable { get; set; } //this

        public CTestBase() { }
    }
```