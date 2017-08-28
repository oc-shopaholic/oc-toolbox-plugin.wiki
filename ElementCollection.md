The class provides a flexible tool for working with cached lists of model elements.
## Method List:
### make($arElementIDList = [])
  * arElementIDList - initial element ID array, optional parameter

Static method, used to intialize a new object of the ElementCollection class.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
```

### isEmpty()

Method returns true if the element list **is empty**.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    if($obList->isEmpty()) {
        return false;
    }
```

### isNotEmpty()

The method returns true if the element list **is not empty**.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    if($obList->isNotEmpty()) {
        //...
    }
```

### getIDList()

Method returns an array of element IDs.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    return $obList->getIDList();
```

### has($iElementID)
  * iElementID - element ID

Method returns true, if the collection contains the element with ID = $iElementID.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    if($obList->has(10)) {
        //...
    }
```

### find($iElementID)
  * iElementID - element ID

Method returns an object ElementItem with ID = $iElementID.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    return $obList->find(10);
```

### clear()

Method clears the collection.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    $obList->clear();
```

### count()

Method returns the amount of elements in a collection.
```php
    $obList = ElementCollection::make([1, 2, 10, 15]);
    return $obList->count();
``````

### intersect($arElementIDList)
 * $arElementIDList - list of element IDs for intersection

Method applies  the array_intersect() function to the collection and the array of element IDs $arElementIDList.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   
   $arElementIDList = [2,14,18];
   $obList->intersect($arElementIDList);
```

### merge($arElementIDList)
 * $arElementIDList - list of element IDs to merge

Method applies array_merge() function to the collection and the array of element IDs $arElementIDList.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   
   $arElementIDList = [2,14,18];
   $obList->merge($arElementIDList);
```

### all()

Method returns an array of objects ElementItem, for all the elements in a collection.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   
   $arElementIDList = [2,14,18];
   $obList->merge($arElementIDList);
```

### skip($iCount)
  * $iCount - number of elements to skip 

Method is used in combination with the take() method to specify the amount of elements needed to be skipped
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->skip(2)->take(1);
```

### take($iCount = 0)
  * $iCount - number of elements to be obtained.

Method returns an array of ElementItem objects. number of obtained elements = $iCount starting from the position specified in the skip() method.
if you send $iCount = 0, you will obtain all elements starting from the position specified in the skip() method.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->skip(2)->take(1);
```

### exclude($iElementID)
  * $iElementID - element ID

Method excludes the element with ID = $iElementID from the collection.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   $obList->exclude(2);
```

### random($iCount)
  * $iCount - number of elements generated

Method returns an array of random ElementItem objects.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->random(2);
```

### page($iPage, $iElementOnPage = 10)
  * $iPage - current page number
  * $iElementOnPage - number of elements on the page

Method returns an array of ElementItem objects for the $iPage page.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->page(2, 10);
```

### first()

Method returns the first ElementItem object in a collection.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->first();
```

### last()

Method returns the last ElementItem object in a collection.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->last();
```

### shift()

Method returns the first ElementItem object in a collection and excludes it from the collection
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->shift();
```

### pop()

Method returns the first ElementItem object in a collection and excludes it from the collection.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   return $obList->shift();
```

### save($sKey)/saved($sKey)
  * $sKey - collection state key to save

Method saves the state of a collection for it to be obtained later.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   $obList->save('my_key');
   
   ...
   
   $obSavedList = ElementCollection::make()->saved('my_key');
   
   //result: $obSavedList == $obList
```

### debug()

Method allows to set a break point while using xDebug in the case of calling collection methods in Twig templates.
```php
   $obList = ElementCollection::make([1, 2, 10, 15]);
   $obList->skip(2)->debug()->take(2);
```