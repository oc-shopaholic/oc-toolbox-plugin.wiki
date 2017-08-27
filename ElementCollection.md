Класс предоставляет гибкий инструмент для работы с закешированными списками элементов модели.

## Список методов:
### make($arElementIDList = [])
  * arElementIDList - начальный массив ID элементов, необязательный параметр

Статический метод, необходим для инициализации нового объекта класса ElementCollection.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
```

### isEmpty()

Метод возвращает true, если список элементов **пуст**.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    if($obList->isEmpty()) {
        return false;
    }
```

### isNotEmpty()

Метод возвращает true, если список элементов **не пуст**.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    if($obList->isNotEmpty()) {
        //...
    }
```

### getIDList()

Метод возвращает массив ID элементов.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    return $obList->getIDList();
```

### has($iElementID)
  * iElementID - ID элемента

Метод возвращает true, если коллекция содержит элемент с ID = $iElementID.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    if($obList->has(10)) {
        //...
    }
```

### find($iElementID)
  * iElementID - ID элемента

Метод возвращает объект ElementItem с ID = $iElementID.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    return $obList->find(10);
```

### clear()

Метод очищает коллекцию.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    $obList->clear();
```

### count()

Метод возвращает количетсво элементов коллекции.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    return $obList->count();
``````

### intersect($arElementIDList)
 * $arElementIDList - список ID элементов для объеденения

Метод применяет функцию array_intersect() для коллекции и массива ID элементов $arElementIDList.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   
   $arElementIDList = [2,14,18];
   $obList->intersect($arElementIDList);
```

### merge($arElementIDList)
 * $arElementIDList - список ID элементов для объеденения

Метод применяет функцию array_merge() для коллекции и массива ID элементов $arElementIDList.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   
   $arElementIDList = [2,14,18];
   $obList->merge($arElementIDList);
```

### all()

Метод возвращает массив объектов ElementItem, для всех элементов коллекции.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   
   $arElementIDList = [2,14,18];
   $obList->merge($arElementIDList);
```

### skip($iCount)
  * $iCount - количество элементов, которе необходимо пропустить

Метод используется вместе с методом take(), для задания количества элементов, которе необходимо пропустить.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->skip(2)->take(1);
```

### take($iCount = 0)
  * $iCount - количество элементов, которе необходимо получить

Метод возвращает массив объектов ElementItem. Количество полученных элементов = $iCount, начиная с позиции, заданной в методе skip().
Если передать $iCount = 0, то будут получены все элементы, начиная с позиции, заданной в методе skip().
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->skip(2)->take(1);
```

### exclude($iElementID)
  * $iElementID - ID элемента

Метод удаляет из коллекции элемент с ID = $iElementID
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   $obList->exclude(2);
```

### random($iCount)
  * $iCount - количество получаемых элементов

Метод возвращает массив случайны объектов ElementItem.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->random(2);
```

### page($iPage, $iElementOnPage = 10)
  * $iPage - номер текущей страницы
  * $iElementOnPage - количество элементов на странице

Метод возвращает массив объектов ElementItem, для страницы $iPage
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->page(2, 10);
```

### first()

Метод возвращает первый объект ElementItem в коллекции.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->first();
```

### last()

Метод возвращает последний объект ElementItem в коллекции.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->last();
```

### shift()

Метод возвращает первый объект ElementItem в коллекции и удаляет его из коллекции.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->shift();
```

### pop()

Метод возвращает последний объект ElementItem в коллекции и удаляет его из коллекции.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->shift();
```

### save($sKey)/saved($sKey)
  * $sKey - ключ для сохранения состояния коллекции

Метод сохраняет в памяти состояние коллекции для повторного получения этого состояния.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   $obList->save('my_key');
   
   ...
   
   $obSavedList = ElementCollection::make()->saved('my_key');
   
   //result: $obSavedList == $obList
```

### debug()

Метод позволяет устанавливать break point при использовании xDebug, в случае вызова методов коллекции в Twig шаблонах.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   $obList->skip(2)->debug()->take(2);
```