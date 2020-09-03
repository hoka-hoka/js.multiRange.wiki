Функция вызова _multiRange_ плагина _jquery.multiRange_ должна находится в прототипе объекта JQuery. Это делается для того, чтобы мы имели возможность обращаться к плагину, вызывая цепочку вида:
```
$('selector').myPluginFunction(...);
```
Именно поэтому плагин записывается в прототип JQuery следующим образом:
```
$.fn.examplePlugin = Object.assign <ExamplePluginFunction, ExamplePluginGlobalOptions>(
  function( this: JQuery, options: ExamplePluginOptions): JQuery {
    options = $.extend({}, $.fn.examplePlugin.options, options);
  },
  { // global default options
    options: {
      outputSelector: null
    }
  }
)
```
Перед вызовом метода объединения объектов выполняется их приведение типов.
Каждое свойство объекта-конструктора преобразуется к своему интерфейсу. Интерфейс _ExamplePluginFunction_ описывает свойства функционального объекта, а интерфейс _ExamplePluginOptions_ свойства объекта с опциями по умолчанию.
```
interface ExamplePluginFunction {
  (options: ExamplePluginOptions): JQuery;
}
interface multiRangeDefaultSettings {
  options: multiRangeOptionsSettings,
}
interface ExamplePluginOptions {
  outputSelector: string;
  outputColor?: string;
}
interface multiRange extends ExamplePluginGlobalOptions, ExamplePluginFunction { }

interface JQuery {
  multiRange: multiRange;
}
```
При организации MVC использовалась схема с пассивных видом (MVP).
Данные виду предоставляет контроллер. Вид с моделью никак не связаны. Подписчиком является только контроллер (рис. 1). Пользователь управляет приложением через контроллер, а вид служит исключительно для отображения информации о модели и пользователь его лишь видит.
Для сообщения о событиях использовался патерн Publish-Subscribe в виде реализации класса EventEmitter. Главные методы этой реализации - "on" для добавления обработчиков и "emit" для вызова обработчика.

<p align="center">
<img src="https://raw.githubusercontent.com/hoka-hoka/multirange/master/UML.png"/>
</p>
<div align="center">Рисунок 1 - UML-диаграмма приложения</div>


