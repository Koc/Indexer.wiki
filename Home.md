# Компонент индексации в системы хранения данных из произвольных источников.

## Главные роли:
- [`Provider`](https://github.com/Koc/Indexer/blob/master/Provider.php) - Провайдер данных. Отдает айдишники пачками или же отдает данные по айдишникам. Может сказать, сколько у нас всего данных, если реализовывает [`CountableProvider`](https://github.com/Koc/Indexer/blob/master/CountableProvider.php).
- [`Entry`](https://github.com/Koc/Indexer/blob/master/Entry.php) - Подготовленная запись, которую нужно сохранить в индексе, содержит уникальный айди и поля с данными, по которым потом будем производить поиск.
- [`Persister`](https://github.com/Koc/Indexer/blob/master/Persister.php) - Производит операции над индексом (CRUD), сохраняет набор из `Entry` в индексе.
- [`Indexer`](https://github.com/Koc/Indexer/blob/master/Indexer.php) - Фасад по управлению всем этим.

## Второстепенные роли:
- [`IndexationObserver`](https://github.com/Koc/Indexer/blob/master/IndexationObserver.php) - Обсервер, который вешается на [`ObservableIndexer`](https://github.com/Koc/Indexer/blob/master/ObservableIndexer.php) и чьи методы будут вызываться `Indexer`'ом, когда внутри него будут происходить изменения.
- [`Serializer`](https://github.com/Koc/Indexer/blob/master/Serializer.php) - Сериализует данные, полученные от `Provider` (он возвращает `object`/`array`) в `Entry`

## Актеры-реализации:

### `Provider`:
- [`DoctrineQueryBuilderProvider`](https://github.com/Koc/Indexer/blob/master/Doctrine/DoctrineQueryBuilderProvider.php) - Выгребает данные из базы при помощи Doctrine. Вызывает метод репозитория, этот метод должен вернуть `QueryBuilder`. Фишка этого провайдера в том, что мы можем сделать простой быстрый запрос на получение пачек айдишников. Если у нас интовый айдишник - то будет использоваться стратегия разбиения на пачки `AND WHERE id > :last_id LIMIT :batch_size`, если же UUID - то стандартный limit/offet, но и он будет достаточно быстрый - мы же только айди выбираем, остальные данные будут в другом запросе вытянуты. Поддержки составных айди нет, но она и не сильно нужна (на моем проекте так точно).  Можно отнаследоваться от этого провайдера и настроить `QueryBulder` для какой-то из фазы, например:
  - добавить джоины и гидрации для запроса на выборку данных по айдишникам в методе `prepareSelectQueryBuilder`)
  - загрузить какие-то дополнительные данные из связанных таблиц через быстрый `WHERE IN` в методе `transformResult`
- [`TracerableProvider`](https://github.com/Koc/Indexer/blob/master/Provider/TracerableProvider.php) - Оборачивает внутренний провайдер и считает, сколько тот работает.

### `Persister`:
- [`ElasticaPersister`](https://github.com/Koc/Indexer/blob/master/Elastica/ElasticaPersister.php) - Персистер в еластиксерч через еластику.
- [`SerializerAwarePersister`](https://github.com/Koc/Indexer/blob/master/Persister/SerializerAwarePersister.php) - Персистер, который сериализует данные перед тем, как направить их настоящему персистеру. Мне это нужно для того, что б немного поменять данные, которые попадают в Еластик и Сфинкс - для каждого из них свой маленький сериализатор.
- [`ChainPersister`](https://github.com/Koc/Indexer/blob/master/Persister/ChainPersister.php) - Позволяет писать сразу в несколько систем хранения.

### `Indexer`:
- [`BatchedIndexer`](https://github.com/Koc/Indexer/blob/master/Indexer/BatchedIndexer.php) - Стандартный и самый общий индексер. Дробит по пачкам данные, полученные извне и от провайдера. Тут еще прикол в том, что мы от провайдера получаем сразу 50 тыс айдишников через легкий запрос, расслаиваем их по тысяче и дальше через более сложный запрос с `WHERE IN in IN (:ids)` догрузим недостающие данные
- [`QueuedIndexer`](https://github.com/Koc/Indexer/blob/master/Async/QueuedIndexer.php) - Индексер, который нифига не работает а только отправляет сообщения в очередь, что мол неплохо было бы выполнить определенные действия.

### `IndexationObserver`:
- [`NullIndexationObserver`](https://github.com/Koc/Indexer/blob/master/IndexationObserver/NullIndexationObserver.php) - просто заглушка, которая ничего не делает.
- [`ConsoleIndexationObserver`](https://github.com/Koc/Indexer/blob/master/IndexationObserver/ConsoleIndexationObserver.php) - Выводит данные в консоль о том, что сейчас происходит. Можно прикрутить прогрессбар.

## Консольная команда для индексации:
- [`PopulateIndexCommand`](https://github.com/Koc/Indexer/blob/master/Command/PopulateIndexCommand.php) - Ничего особенного. Если у нас используется отложенный индексер - операции `clear` и `reindex` мы выполним от настоящего индексера. Он будет накапливать айдишники пачками и их уже отправлять в очередь.