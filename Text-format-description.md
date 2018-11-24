# Описание текстового формата.


## Общее описание
Представляет собой иерархическое дерево в форме: **ключ = список значений + список "дочерних" ключей**.
```sh
Ключ: строковый литерал, имя, которое уникально среди других ключей его родителя.
Значение: простой объект (строка, число) или составной объект (набор ключей- значений).
```

**Строковое значение:**
это последовательность символов Unicode, которые либо заключены в двойные кавычки, либо являются непрерывной последовательностью символов букв, цифр или знака подчеркивания "_".  Часто в описаниях параметр передается словом - строкой без разделений пробелом и без специальных символов - для них и сделана упрощенная форма строки без кавычек.

Ключ отделен от его значений двоеточием. Разделителем в списке значений является пробел (запятая - дополнительный символ для повышения читаемости).

Иерархичность (вложенность) передается новой строкой и табуляторным смещением подобно языку Python. Вложенность имеет ключевое значение при определении структуры написанного.

### Simple examples:

- **Key - Value**

```
Name: NameOfObjects
Description: "This's an example of a description."
LifeTime: 99.99
```

Reflection to C# code:
``` c#
class CSomeClass
{
	public string Name;
	public string Description { get; private set; }
	float _life_time; //auto name changing to LifeTime
}
```

- **Key - List of Values**

```
Names: Name1, Name2, Name3
Masks: "###.##", "**.*.*"
Ids: 324, 567, 454
```
Reflection to C# code:
``` c#
class CSomeClass
{
	public string[] Names;
	public List<string> Masks { get; private set; }
	HashSet<uint> _ids; //auto name changing to Ids
}
```

- **Dictionary**

```
Dict: 
	dickey1: 1
	dickey2: 2
```

Reflection to C# code:
``` c#
class CSomeClass
{
	public Dictionary<string, int> _dict;

	public CTestClassCollectionsAtom()
	{
	    _dict = new Dictionary<string, int>();
	}

	public void Init1()
	{
	    _dict.Add("dickey1", 1);
            _dict.Add("dickey2", 2);
        }
}
```