В основном код должен в плане оформления должен следовать:

* Для Java - [Google Java Styleguide](https://google.github.io/styleguide/javaguide.html)
* Для Kotlin - [Kotlin Styleguide](https://kotlinlang.org/docs/reference/coding-conventions.html)

### Структура папок в проекте

В корневом разделе проекта лежат основные папки:
1. **di** - тут все, что связано с [Dagger 2](https://github.com/unitbean/UBAndroid/wiki/Dagger-2)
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

**Разметка**

Порядок следования атрибутов в XML-разметке:
1. _xmlns_
1. _android_
1. _style_
1. _tools_, _app_, _other_

В порядке следования _android_-атрибутов следует придерживаться правил:
- _id_ всегда первый
- _width_, _height_ - далее
- потом следуют все остальные

Правила нейминга _id_-атрибутов рассмотрим на следующем примере:

Есть view с идентификатором `tv_categories_title_text`, находящаяся на экране `CategoriesActivity`, которая выступает заголовком категорий. Для названия используется [snake_case](https://ru.wikipedia.org/wiki/Snake_case). Состав идентификатора:

`tv` - тип view, идентификатор которого мы указываем. Используется аббревиатура из первых букв (`TextView`)

`categories` - хост-view, на котором находится view

`title_text` - описание view, и/или его роль на экране

Данное подробное описание служит для того, чтобы в момент обращения к идентификатору `view` было минимум коллизий названий, позволяющих быстро найти нужную `view`