The class provides a flexible tool for single element data caching. The model data is cached as a data array. While working with an object of the ElementItem class the cached data arrray could be accessed through the object's properties ($obItem->id, $obItem->name).

## Method List:
### make($iElementID, $obElement = null)
  * iElementID - model element ID
  * obElement - model object, optional parameter

Static method used to intialize a new object of the ElementItem class. the element's data array is obtained from cache.
```php
    $obItem = ElementItem::make(1);
    echo $obItem->id;
```

### makeNoCache($iElementID, $obElement = null)
  * iElementID - model element ID
  * obElement - model object, optional parameter

Static method used to intialize a new object of the ElementItem class.
Element's data array is created from the model's object without using cache.
```php
    $obItem = ElementItem::makeNoCache(1);
    echo $obItem->id;
```

### clearCache($iElementID)
  * iElementID - model element ID

Static method for clearing an element's cache.
```php
    ElementItem::clearCache(1);
```

### isEmpty()

Method returns true, if you **failed** to obtain the element's data from an object or cache.
```php
    $obItem = ElementItem::make(10);
    if($obItem->isEmpty()) {
        return false;
    }
```

### isNotEmpty()

Method returns true, if you successfully obtained the element's data from an object or cache.
```php
    $obItem = ElementItem::make(10);
    if($obItem->isNotEmpty()) {
        //...
    }
```

### toArray()

Method returns an array of the elements data.
```php
    $obItem = ElementItem::make(10);
    return $obItem->toArray();
```

### toJSON()

Method returns a JSON string of the elements data array.
```php
    $obItem = ElementItem::make(10);
    return $obItem->toJSON();
```

### getObject()

Method returns the model's object.
```php
    $obItem = ElementItem::make(10);
    $obModel = $obItem->getObject();
```