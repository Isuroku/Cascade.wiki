### Наследование ключей, переопределение и удаление наследованных ключей и значений.

[1. Именование ключей и написание путей к нужному ключу](#11)

[2. Установка строкового имени ключу массива. #Name](#12)

[3. Вставка уже написанного ключа. #Insert](#13)

[4. Дополнение вставленного ключа. +](#14)

<a name="11"></a>
#### Именование ключей и написание путей к нужному ключу

```c#
Key1:
	Key11: Value11
	Key12: Value12
```
Это простые ключи и их имена: Key1, Key11, Key12.
Соотвественно и пути будут перечислением имен с разделением через симовол '/'. Например: Key1/Key12 - до ключа Key12.

Особенности возникают когда у нас описание массива объектов.
```c#
Unit: Swordman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25
Weapon: Sword
--
Unit: Axeman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25  
Weapon: Axe
--
Unit: Spearman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25  
Weapon: Spear
```

Каждый объект, элемент массива, тоже ключ, но его именем является индекс в этом массиве. Описание объекта Swordman находится в ключе с именем 0, Axeman - 1  и т.д.

Поэтому если нам надо написать путь к угловой скорости Axeman (MovingParams) путь будет такой: 1/MovingParams/AngleSpeed.

<a name="12"></a>
#### Установка строкового имени ключу массива. #Name

Чтобы путь "1/MovingParams/AngleSpeed" был более понятным нам необходимо заменить имя 1 на что-то более привлекательное. Применим команду #Name.

```c#
#Name Swordman
Unit: Swordman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25
Weapon: Sword
--
#Name Axeman
Unit: Axeman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25  
Weapon: Axe
--
#Name Spearman
Unit: Spearman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25  
Weapon: Spear
```
Теперь путь будет: Axeman/MovingParams/AngleSpeed.

<a name="13"></a>
#### Вставка уже написанного ключа. #Insert

У всех трех объектов выше одинаковые параметры движения. Два нижних могут вставить себе эти параметры определенные у первого объекта.

```c#
#Name Swordman
Unit: Swordman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25
Weapon: Sword
--
#Name Axeman
Unit: Axeman
MovingParams:
	#Insert key: Swordman/MovingParams //первый способ - вставляется только содержимое ключа
Weapon: Axe
--
#Name Spearman
Unit: Spearman
#Insert key: Swordman/MovingParams parent //второй - сам ключ с содержимым
Weapon: Spear
```

<a name="14"></a>
#### Дополнение вставленного ключа. +

Иногда надо дополнить значение вставленного ключа или дописать ему подключ со своими значениями.

```c#
#Name Swordman
Unit: Swordman
MovingParams:
	Walk: 10
	Run: 15
	AngleSpeed: 25
Weapon: Sword
--
Unit: Axeman
#Insert key: Swordman/MovingParams parent
+MovingParams: //дополняем вставленный ключ MovingParams подключом Size
	Size: 8
Weapon: Axe
--
Unit: Spearman
MovingParams: //у Axeman будет также
	Walk: 10
	Run: 15
	AngleSpeed: 25
	Size: 8
Weapon: Spear
```