Класс предоставляет гибкий инструмент для кеширования данный одного элемента модели. Данные модели кешируются как массив
данных. При работе с объектом класса ElementItem, доступ к закешированному массиву данных возможен через обращене к свойствам
объекта ($obItem->id, $obItem->name).

## Список методов:
### make($iElementID, $obElement = null)
  * iElementID - ID элемента модели
  * obElement - объект модели, необязательный параметр

Статический метод, необходим для инициализации нового объекта класса ElementItem. Массив данных элемента берется из кеша.
```php
    $obItem = ElementItem::make(1);
    echo $obItem->id;
```

### makeNoCache($iElementID, $obElement = null)
  * iElementID - ID элемента модели
  * obElement - объект модели, необязательный параметр

Статический метод, необходим для инициализации нового объекта класса ElementItem.
Массив данных элемента формируется из объекта модели, без использования кеша.
```php
    $obItem = ElementItem::makeNoCache(1);
    echo $obItem->id;
```

### clearCache($iElementID)
  * iElementID - ID элемента модели

Статический метод для очистки кеша элемента.
```php
    ElementItem::clearCache(1);
```

### isEmpty()

Метод возвращает true, если **не удалось** получить данные элемента из кеша или объекта.
```php
    $obItem = ElementItem::make(10);
    if($obItem->isEmpty()) {
        return false;
    }
```

### isNotEmpty()

Метод возвращает true, если удалось получить данные элемента из кеша или объекта.
```php
    $obItem = ElementItem::make(10);
    if($obItem->isNotEmpty()) {
        //...
    }
```

### toArray()

Метод возвращает массив данных элемента.
```php
    $obItem = ElementItem::make(10);
    return $obItem->toArray();
```

### toJSON()

Метод возвращает JSON строку массива данных элемента.
```php
    $obItem = ElementItem::make(10);
    return $obItem->toJSON();
```

### getObject()

Метод возвращает объект модели.
```php
    $obItem = ElementItem::make(10);
    $obModel = $obItem->getObject();
```