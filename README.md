[Русский](#русский) | [English](#english)

---

[![Latest Stable Version](https://img.shields.io/packagist/v/rosgear/rg-wd-tags.svg)](https://packagist.org/packages/rosgear/rg-wd-tags)
[![Total Downloads](https://img.shields.io/packagist/dt/rosgear/rg-wd-tags.svg)](https://packagist.org/packages/rosgear/rg-wd-tags)
[![Author](https://img.shields.io/badge/author-anton.tivonenko@gmail.com-blue.svg)](mailto:anton.tivonenko@gmail)
[![Source Code](https://img.shields.io/badge/source-rosgear/rg--wd--tags-blue.svg)](https://github.com/rosgear/rg-wd-tags)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg)](https://github.com/rosgear/rg-wd-tags/blob/main/LICENSE)
![Component type: widget](https://img.shields.io/badge/component%20type-widget-green.svg)
![Component ID: rg-wd-tags](https://img.shields.io/badge/component%20id-rg.wd.tags-green.svg)
![php 8.2+](https://img.shields.io/badge/php-min%208.2-red.svg)

<a name="русский"></a>
## <img src="https://raw.githubusercontent.com/rosgear/rg-wd-tags/refs/heads/main/assets/images/icon.svg" width="64px" height="64px" align="absmiddle"> Виджет «Список объектов связанных с меткой»

Виджет предназначен для отображения на веб‑странице списка объектов из базы данных, отфильтрованных по заданной метке (тегу), с возможностью настройки параметров вывода.

### Пример применения
#### с менеджером виджетов:
```
$list = Ge::$app->widgets->get('rg.wd.tags',  ['sort' => 'date', limit' => 10]);
$list->run();
```
#### в шаблоне:
```
$this->widget('rg.wd.tags', [
    'mode'       => 'list',
    'sort'       => ['default' => 'date,a'],
    'pagination' => ['defaultLimit' => 20],
    'itemsView'  => '/partials/tag-items',
    'pager'      => [
        'itemTpl'       => '<li>{link}</li>',
        'activeItemTpl' => '<li class="active">{link}</li>',
        'options'       => ['class' => 'justify-content-center']
    ]
]);
```
#### с namespace:
```
use Rg\Widget\Tags\Widget as List;
echo List::widget(['mode' => 'list', pagination' => ['limit' => 20]]);
```
если namespace ранее не добавлен в PSR, необходимо выполнить:
```
Ge::$loader->addPsr4('Rg\Widget\Tags\\', Ge::$app->modulePath . '/rg/rg.wd.tags/src');
```

### Установка

Для добавления виджета в ваш проект, вы можете просто выполнить команду ниже:

```
$ composer require rosgear/rg-wd-tags
```

или добавить в файл composer.json вашего проекта:
```
"require": {
    "rosgear/rg-wd-tags": "*"
}
```
или скачать архив на [странице виджета](https://rosgear.ru/component/rg-wd-tags/) в каталоге приложений RosGear.

После добавления виджета в проект выполните его установку в редакцию веб‑приложения с помощью Панели управления GePanel.

<a name="english"></a>
## <img src="https://raw.githubusercontent.com/rosgear/rg-wd-tags/refs/heads/main/assets/images/icon.svg" width="64px" height="64px" align="absmiddle"> Widget «List of objects associated with the tag»

The widget is designed to display on a web page a list of objects from a database, filtered by a specified label (tag), with the ability to customize the output parameters.

### Installation

To add the widget to your project, you can simply run the command below:

```
$ composer require rosgear/rg-wd-tags
```

or add to your project's composer.json file:
```
"require": {
    "rosgear/rg-wd-tags": "*"
}
```
or download the archive from the [widget page](https://rosgear.ru/component/rg-wd-tags/) in the RosGear application catalog.

After adding the widget to the project, install it into the web application edition using the GePanel Control Panel.
