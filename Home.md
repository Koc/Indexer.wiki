# Компонент индексации в системы хранения данных из произвольных источников.

## Главные роли:
- [`Provider`](https://github.com/Koc/Indexer/blob/master/Provider.php) - Провайдер данных. Отдает айдишники пачками или же отдает данные по айдишникам. Может сказать, сколько у нас всего данных, если реализовывает [`CountableProvider`](https://github.com/Koc/Indexer/blob/master/CountableProvider.php).
- [`Entry`](https://github.com/Koc/Indexer/blob/master/Entry.php) - Подготовленная запись, которую нужно сохранить в индексе, содержит уникальный айди и данные, по которым потом будем производить поиск.
- [`Persister`](https://github.com/Koc/Indexer/blob/master/Persister.php) - Производит операции над индексом (CRUD), сохраняет набор из `Entry` в индексе.
- [`Indexer`](https://github.com/Koc/Indexer/blob/master/Indexer.php) - Фасад по управлению всем этим.

## Второстепенные роли:
- [`IndexationObserver`](https://github.com/Koc/Indexer/blob/master/IndexationObserver.php) - Обсервер, который вешается на [`ObservableIndexer`](https://github.com/Koc/Indexer/blob/master/ObservableIndexer.php) и чьи методы будут вызываться `Indexer`'ом, когда внутри него будут происходить изменения.
- [`Serializer`](https://github.com/Koc/Indexer/blob/master/Serializer.php) - Сериализует данные, полученные от `Provider` (он возвращает `object`/`array`) в `Entry`

## Актеры-реализации:

### `Provider`:
- [`DoctrineQueryBuilderProvider`](https://github.com/Koc/Indexer/blob/master/Doctrine/DoctrineQueryBuilderProvider.php) - Выгребает данные из базы при помощи Doctrine. Вызывает метод репозитория, этот метод должен вернуть `QueryBuilder`. Фишка этого провайдера в том, что мы можем сделать простой быстрый запрос на получение пачек айдишников. Если у нас интовый айдишник - то в запрос можно добавить `AND WHERE id > :last_id LIMIT :batch_size`, если же UUID - то стандартный limit/offet, но и он будет достаточно быстрый - мы же только айди выбираем, остальные данные будут в другом запросе вытянуты. Поддержки составных айди нет, но она и не сильно нужна (на моем проекте так точно).  Можно отнаследоваться от этого провайдера и настроить `QueryBulder` для какой-то из фазы, например:
  - добавить джоины и гидрации для запроса на выборку данных по айдишникам в методе `prepareSelectQueryBuilder`)
  - загрузить какие-то дополнительные данные из связанных таблиц через быстрый `WHERE IN` в методе `transformResult`
- [`TracerableProvider`](https://github.com/Koc/Indexer/blob/master/Provider/TracerableProvider.php) - Оборачивает внутренний провайдер и считает, сколько тот работает.

### `Persister`: