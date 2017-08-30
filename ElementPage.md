[ElementPage](https://github.com/lovata/oc-toolbox-plugin/blob/master/classes/component/ElementPage.php)
is abstract class for components.
Return object of ElementItem class for model or 404 error page.
Component get model object by 'slug' param.

## Method list
### get()

Return object of ElementItem class.
```twig
[ElementPage]
slug = "{{ :slug }}"
==

{% set obItem = ElementPage.get() %}
<div data-id="{{ obItem.id }}">
    <h1>{{ obItem.name }}</h1>
    <div>{{ obItem.description|raw }}</div>
</div>
```