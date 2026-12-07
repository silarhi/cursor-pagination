---
title: From 1.x to 2.x
description: Upgrade silarhi/cursor-pagination from 1.x to 2.0, then through the behavior changes of the 2.x minors.
sidebar:
    order: 1
---

Upgrade to 2.0 first, then read the sections of the minors between your version and the latest one: each lists the
behavior changes that may need an action from you.

## 2.0

2.0 changes no API: it raises the requirements.

| Dependency   | 1.x          | 2.0  |
| ------------ | ------------ | ---- |
| PHP          | 8.0+         | 8.2+ |
| doctrine/orm | ^2.5 or ^3.0 | ^3.0 |

Stay on 1.x until your application runs PHP 8.2 and doctrine/orm 3: see the
[doctrine/orm upgrade notes](https://github.com/doctrine/orm/blob/3.0.0/UPGRADE.md). Then require 2.x:

```bash
composer require silarhi/cursor-pagination:^2.0
```

## 2.1.1

- **Every iteration starts from the first page.** Before 2.1.1, a `foreach` stopped with `break` left its cursor
  behind, and the next iteration over the same `CursorPagination` resumed there. If you relied on that to resume a
  batch, filter the query instead: see
  [resume an interrupted batch](/guides/batch-processing/#resume-an-interrupted-batch).
- **Array access on `OrderConfigurations` checks its value.** Setting anything other than an `OrderConfiguration`
  throws an `InvalidArgumentException`, and `$configurations[] = $configuration` appends, like `add()`.

## 2.2

- **`$fetchJoinCollection` defaults to `null` instead of `true`.** A query without joins takes one query per page
  instead of two, with the same results. To keep two queries per page, pass `true`:

    ```php
    // src/User/UserBatchProcessor.php
    use Silarhi\CursorPagination\Pagination\CursorPagination;

    // ...

    $pagination = new CursorPagination($queryBuilder, $configurations, 100, fetchJoinCollection: true);
    ```

- **An `OrderConfigurations` offset must be an integer.** `$configurations['createdAt'] = $configuration` throws an
  `InvalidArgumentException`: use integer keys, or `add()`.
- **Composite cursors add a bound on their leading column**, `a >= :x AND (a > :x OR …)`. It matches the same rows,
  and needs no action. See [the leading bound](/guides/composite-cursors/#the-leading-bound).

## 2.3

Misconfigurations that skipped rows silently now throw a `LogicException` before the first page. Fix the ones you
hit; see [exceptions](/reference/exceptions/) for the messages.

- **Remove `setFirstResult()` from the `QueryBuilder`.** The offset applied to every page, and skipped rows on each of
  them. `getResults()` and `count()` throw when it is set. To start after the rows already processed, filter on the
  order instead:

    ```php
    // src/User/UserBatchProcessor.php
    // ...

    // Before
    $queryBuilder = $userRepository->createQueryBuilder('u')
        ->setFirstResult(1000);

    // After
    $queryBuilder = $userRepository->createQueryBuilder('u')
        ->where('u.id > :lastProcessedId')
        ->setParameter('lastProcessedId', $lastProcessedId);
    ```

- **End the order with a unique field.** Several configurations all declared `isUnique: false` throw, as a single one
  already did. A single one is now checked before the first page, instead of the second:

    ```php
    // src/User/UserBatchProcessor.php
    use App\Entity\User;
    use Silarhi\CursorPagination\Configuration\OrderConfiguration;
    use Silarhi\CursorPagination\Configuration\OrderConfigurations;

    // ...

    // Before: throws since 2.3
    $configurations = new OrderConfigurations(
        new OrderConfiguration('u.tenantId', static fn (User $user) => $user->getTenantId(), isUnique: false),
        new OrderConfiguration('u.createdAt', static fn (User $user) => $user->getCreatedAt(), isUnique: false),
    );

    // After
    $configurations = new OrderConfigurations(
        new OrderConfiguration('u.tenantId', static fn (User $user) => $user->getTenantId(), isUnique: false),
        new OrderConfiguration('u.createdAt', static fn (User $user) => $user->getCreatedAt(), isUnique: false),
        new OrderConfiguration('u.id', static fn (User $user) => $user->getId(), isUnique: true),
    );
    ```

- **An empty `OrderConfigurations` throws**, instead of fetching the first page again and again.
- **`count()` on an `UPDATE` or `DELETE` query builder throws.** Paginate a `SELECT` query.
- **`count()` counts rows on a query that only selects scalar fields**, joined rows included, or the groups of a
  grouped query. Before 2.3, it failed on such a query, unless `useOutputWalkers: false` counted its distinct root
  entities: with joins, that number can differ. A query that selects entities still counts them.
- **To-one joins no longer enable `fetchJoinCollection`**: one query per page instead of two, with the same results.

## 2.4

- **On doctrine/orm 3.7 and later, pages run through Doctrine's `CursorPaginator`**, through the new
  [adapters](/reference/adapters/). The results are the same, and a full last page is no longer followed by a query
  for an empty page. To keep Doctrine's `Paginator` on doctrine/orm 3.x, pass its adapter:

    ```php
    // src/User/UserBatchProcessor.php
    use Silarhi\CursorPagination\Adapter\DoctrinePaginatorAdapter;
    use Silarhi\CursorPagination\Pagination\CursorPagination;

    // ...

    $pagination = new CursorPagination($queryBuilder, $configurations, 100, adapter: new DoctrinePaginatorAdapter());
    ```

- **`cursor_order_<n>` is reserved.** An order configuration on an expression other than `alias.field`
  (`IDENTITY(p.author)`, a function) is also selected as a hidden result variable of that name. Rename any result
  variable of your query that uses it.
