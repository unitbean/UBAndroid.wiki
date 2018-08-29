В основном код должен в плане оформления должен следовать:

* Для Java - [Google Java Styleguide](https://google.github.io/styleguide/javaguide.html)
* Для Kotlin - [Kotlin Styleguide](https://kotlinlang.org/docs/reference/coding-conventions.html)

### Структура папок в проекте

В корневом разделе проекта лежат основные папки:
1. **di** - тут все, что связано с [Dagger 2](https://github.com/GeniusRUS/UBAndroid/wiki/Dagger-2)
1. **ui** - тут все экраны, и связанные с ними `Presenters`, `Interactors`, etc
1. **utils** - тут служебные и переиспользуемые компоненты, типа `Extension`-функций, методов логгирования, получения из `SharedPreferences` и пр.
1. **Application** - класс, расширяющий `android.app.Application`

Рассмотрим более детально подпапки:
* **di**: `components`, `modules`, `scopes`, `services` - тут комментарии излишни, все папки соответствуют компонентам для работы Dagger 2
* **ui**: папки с экранами. Структура папок с экранами: `activities`, `adapters`, `fragments`, `interactors`, `interfaces`, `models`, `presenters`, `repositories`, `views`

Отдельно стоит напомнить (он есть в доках выше) про порядок следования элементов класса:

**Java**
1. статические переменные: public, protected, private
1. переменные класса: public, protected, private
1. конструкторы
1. override-методы
1. методы класса: группировка по области видимости и по удобству чтения
1. внутренние классы
1. внутренние интерфейсы

**Kotlin**

1. свойства класса (properties)
1. блок инициализации
1. второстепенные конструкторы
1. методы класса
1. companion-object