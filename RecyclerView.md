RecyclerView - это современная реализация списка в Android.

Основная концепция этого виджета - это переиспользование `ViewHolder`'ов для экономии памяти устройства (`ListView` держит в памяти все свои элементы, в т.ч. и их представления).
Для реализации этого переиспользования необходимо создать адаптер для `RecyclerView`, наследующий `RecyclerView.Adapter<T>`. В теле адаптера нас интересуют 3 метода, обязательных к переопределению:
1. `onCreateView` - он создает `ViewHolder`'ы нужного типа, "раздувая" нужные разметки и передавая вновь созданную `View` в конструктор `ViewHolder`'а
1. `onBindViewHolder` - этот метод вызывается, когда необходимо "привязать" `ViewHolder` к данным на конкретной позиции
1. `getItemCount` - этот метод возвращает количество ячеек, которое будет содержать визуально `RecyclerView`

Для определения типа ячейки, которую нужно создать, есть также метод:
`getItemViewType`, возвращающий целочисленное значение, на которое можно ориентироваться в методе `onCreateView`

Данный подход предоставляет широкий набор возможностей работы со списком, как то:
1. Создание элементов разных типов в одном списке
1. Обновление данных, как полное (`notifyDataSetChanged()`), так и частичное, с поддержкой анимации обновления
1. Перемещение карточек на другую позицию списка
1. Смахивание карточек жестом с соответствующем Callback'ом
1. Поддержка кастомных Payload'ов для частичной смены данных в карточке
1. Работа с вложенными и дочерними списками. Работа с `CoordinatorLayout` из коробки

Нажатия на элементы `ViewHolder`'а обрабатываются также, как и на обычные `View`, но в теле каждого `OnClickListener`'а содержится вызов слушателя, который мы определяем в базовом классе, и который все клики доставляет туда, где мы его реализуем. В основном, это главные разметки, в которых располагается `RecyclerView` - `Fragment`, `Activity`

***

Для полноценной работы нужны три объекта:
1. Экземпляр `RecyclerView` в разметке
1. Установленный `LayoutManager` (можно определить через разметку `RecyclerView` с помощью атрибута `app:layout_manager`)
1. Установленный адаптер

Пример явной установки:
```kotlin
val recyclerView = findViewById<RecyclerView>(R.id.rv_items)
recyclerView.layoutManager = LinearLayoutManager(this)
recyclerView.adapter = CustomRecyclerAdapter()
```

`LayoutManager` отвечает за расположение и перемещение ячеек в `RecyclerView`. Есть стандартные реализации:
1. [LinearLayoutManager](http://blog.nkdroidsolutions.com/android-horizontal-vertical-recyclerview-example/) - линейное отображение, друг за другом. Можно поменять ориентацию, чтобы начало списка было вверху или внизу
1. [GridLayoutManager](https://stackoverflow.com/questions/40587168/simple-android-grid-example-using-recyclerview-with-gridlayoutmanager-like-the) - отображение в виде плитки, но с равными размерами
1. [StaggeredGridLayoutManager](https://stackoverflow.com/questions/29642389/no-good-example-about-recyclerview-and-staggeredgridlayoutmanager-in-android-doc) - отображение в виду плитки, размеры ячеек могут быть неравными

***

Дополнительные материалы:

* [Официальный пример](https://developer.android.com/guide/topics/ui/layout/recyclerview)
* [Anatomy of RecyclerView: a Search for a ViewHolder](https://android.jlelse.eu/anatomy-of-recyclerview-part-1-a-search-for-a-viewholder-404ba3453714)
* [Anatomy of RecyclerView: a Search for a ViewHolder (continued)](https://android.jlelse.eu/anatomy-of-recyclerview-part-1-a-search-for-a-viewholder-continued-d81c631a2b91)