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
