## Введение

Плагин повторяет функциональность программы V8Unpack 2.0, реализован механизм разбора файлов на исходные коды. 

## Краткое описание

* Результаты работы полностью аналогичны [V8Unpack 2.0](http://infostart.ru/public/15695/);
* Работа с памятью улучшена, ошибок при разборе очень больших файлов не наблюдается;
* Распространяется по свободным лицензиям [Apache 2.0](http://www.opensource.org/licenses/apache-2.0) и [EPL 1.0](http://www.opensource.org/licenses/eclipse-1.0) на выбор. 

## Описание для контрибьюторов  

* Возможные доработки: 
 * Сборка из исходных кодов 
 * Использование максимального объема ОЗУ
 * Использование потоков
* Зависимости: 
 * [1CV8Adapters](https://github.com/pbazeliuk/V8Commit/tree/develop/1CV8Adapters) 
 * [V8Commit.Entities](https://github.com/pbazeliuk/V8Commit/tree/develop/V8Commit.Entities) 
 * [V8Commit.Plugins](https://github.com/pbazeliuk/V8Commit/tree/develop/V8Commit.Plugins)
 * System.ComponentModel.Composition
* [Исходный код](https://github.com/pbazeliuk/V8Commit/tree/develop/V8Commit.Plugins/Plugin.Parse.V8Unpack20)