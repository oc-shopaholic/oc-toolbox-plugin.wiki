# Components

  1. [Pagination](https://github.com/lovata/oc-toolbox-plugin/wiki/Component#Pagination)

## Pagination
The component is used to retrieve a list of pagination buttons. The Component provides adaptable settings for editing the pagination pages. The component uses [oc-pagination](https://github.com/kharanenka/oc-pagination).
## Список методов
### getPageFromRequest()
The method getPageFromRequest() allows you to retrieve the current page number if you send the page number as a parameter with the ‘page’ key.
### getCountPerPage()
The getCountPerPage method allows you to retrieve the number of elements on a page listed in the components settings.
### getMaxPage($iCount)
  * **iCount** - the maximum amount of elements

The method getMaxPage allows you to retrieve the number of the last page. It is used to display the “Show More” button.
```twig
{% set iPage = Pagination.getPageFromRequest() %}
{% set iCount = ElementList.count() %}
{% set iMaxPage = Pagination.getMaxPage(iCount) %}

{% if iMaxPage > iPage %}
    <a>Show more</a>
{% endif %}
```
### get($iPage, $iCount)
  * **iPage** - the current page number
  * **iCount** - the maximum amount of elements

The method get allows you to retrieve the data array required to display the navigation buttons.
[data array example](https://github.com/kharanenka/oc-pagination).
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