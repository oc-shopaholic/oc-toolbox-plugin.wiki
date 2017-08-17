# Компоненты

  1. [Pagination](https://github.com/lovata/oc-toolbox-plugin/wiki/Component#Pagination)
  2. [RequestHelper](https://github.com/lovata/oc-toolbox-plugin/wiki/Component#RequestHelper)

## Pagination
Компонент предназначен для получения списка кнопок пагинации.
Компонент предоставляет гибкие настройки для формирования кнопок пагинации.
Компонент использует пакет [oc-pagination](https://github.com/kharanenka/oc-pagination).
## Список методов
### getPageFromRequest()
Метод getPageFromRequest() позволяет получить текущий номер страницы, если вы передаете номер страницы как параметр в запросе с ключом 'page'.
### getCountPerPage()
Метод getCountPerPage позволяет получить количество элементов на странице из настроек компонента.
### getMaxPage($iCount)
  * **iCount** - максимальное количество элементов

Метод getMaxPage позволяет получить номер последней страницы. Используется для отображения кнопки "Показать еще".
```twig
{% set iPage = Pagination.getPageFromRequest() %}
{% set iCount = ElementList.count() %}
{% set iMaxPage = Pagination.getMaxPage(iCount) %}

{% if iMaxPage > iPage %}
    <a>Show more</a>
{% endif %}
```
### get($iPage, $iCount)
  * **iPage** - номерт текущей страницы
  * **iCount** - максимальное количество элементов

Метод get позволяет получить массив с данными, для вывода кнопок пагинации.
[Пример](https://github.com/kharanenka/oc-pagination) массива данных.
```twig
{% set iPage = Pagination.getPageFromRequest() %}
{% set iCount = ElementList.count() %}
{% set arPaginationList = Pagination.get(iPage, iCount) %}

{% if arPaginationList is not empty %}
    {% for arPagination in arPaginationList %}
        <a href="/{{ arPagination.value }}" class="{{ arPagination.class }}">{{ arPagination.name }}</a>
    {% endfor %}
{% endif %}
```

## RequestHelper
Компонент предназначен для получения данных запроса.

## Список методов
### get($sKey)

Получение значения из запроса с ключом **$sKey**.

### onAjaxRequest()

Метод onAjaxRequest используется для реализации ajax запросов, где необходимо получить только обновленный partial.
```javascript

$.request('RequestHelper::onAjaxRequest', {
    update: {'my_partial': '.my_class'}
});
```