Please add new topics __at the top__ of the document under [Topic Pool](#topic-pool)

```md
### Short Topic Title

- Duration:
- Responsible:
- Link:
- Decision:
```

## Topic Pool

Things to discuss when "Next Sync" does not have enough items.

--------------------
## Next Sync

## 2025-09-01

### Unmodeled properties during INSERT

- Responsible: Johannes
- Discussed for data federation. Can we detect unmodeled properties during insert?

### Write through view

- Responsible: Bob
- Follow up on behavior compare to `java` as [documented](https://cap.cloud.sap/docs/java/working-with-cql/query-execution#updatable-views)

### (deep) `@cds.search`

- Responsible: Patrice
- Issue: due to `left join` searching across `to-many` relations may result in duplicate search results
- Decision: push the search down to a subquery, match results with `(ID1, ID2) in ( <search subquery> )`



## 2025-08-25

### `V1` downports via `release-please`

- Responsible: Patrice
- [PR](https://github.com/cap-js/cds-dbs/pull/1208)
- Decision: Do it, but make sure `v1` is not latest. 


### [reCAP] brain storming for session `deep dive into @cap-js/databases` (20 min presentation)

- Duration: 20 min
- Responsible: Patrice & Bob
- Ideas:
  - People should be made aware of the power of path expressions… We should collect samples which illustrate this fact in an understandable
manner. E.g.: scoped queries, expands/inlines and of course classic path traversion
  - streaming
  - …

**Bob** starts with outlining general architecture of our database services https://github.com/cap-js/docs/pull/1667/files **~5mins**

**Patrice** continues with `cds repl` **~10mins**:
 - path expressions (incl. scoped queries)
 - nested projections (inline / expand (with infix filter and query props))
   + `books[title eq 'foo']{ … } === books[where title eq 'foo']{ … } === books { … } where title eq 'foo'`
   + `books[order by title limit 10]{ … } === books { … } order by title limit 10`
   + `author[name eq 'poe']{ books[order by title] { … } }`
 - calculated elements
 - teaser `@assert.constraint` and make some noise for Steffen's presentation

→ Patrice shows CAP CQN -> SQL Compliant CQN Transformation → Handover to Bob for the `toSQL` part
→ prepare SQLs upfront, remove gluecode

**Bob** **~5mins**:
 - streaming (revisit again, cds API not yet available)
 - performance comparison (with ~~SFlight~~ bookshop because we should use the same samples)
   + less statements
   + faster queries
   + DB works harder

### we have about [80 open PRs](https://github.com/cap-js/cds-dbs/pulls), lets see if we can close/merge/update

- Duration: 20 min
- Responsible: Patrice

### 2025-04-28

### The cql-function `round`, behaves different depending on which DB used. SQlite e.g. does not have a negative precision:

HANA:

```js
> await SELECT.one(Books).columns(`round(16.16, -1)`)
{ round: 20 }
```

SQlite:

```js
> await SELECT.one(Books).columns(`round(16.16, -1)`)
{ round: 16 }
```

Options:
- The OData definition of `round` is much easier, so we could adhere [to the spec](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part2-url-conventions.html#sec_round).
- Use the [SAP HANA semantics](https://help.sap.com/docs/HANA_SERVICE_CF/7c78579ce9b14a669c1f3295b0d8ca16/20e6a27575191014bd54a07fd86c585d.html) for `ROUND` for _all_ DBs (as requested by e.g. AFC)

---

- Duration: 5 min
- Responsible: Patrice
- Decision: This is the **OData** `round` function and therefore the hana implementation should be adjusted…


## 2025-01-20

### wildcard expand + group by doesn't skip expand anymore

we removed the expand on purpose: https://github.com/cap-js/cds-dbs/pull/923
This issue originated from a problem with `$apply` → I'd vote not to mixin OData logic into
the dbs-core

- Duration: 10
- Responsible: Patrice / Johannes
- Link: https://github.com/cap-js/cds-dbs/pull/990
- Decision: This will be done in the OData adapter with next major and removed from CQN4SQL

### path expressions inside filter of scoped queries

needed for deep authorization according to Vitaly

- Duration: 10
- Responsible: Patrice
- Link: https://github.com/cap-js/cds-dbs/pull/991
- Decision: PARKED - first we cover @assert.constraint

### Collate ruins HANA perfomance?

quite some discussion going on in the issue, what is the state of this issue?

- Duration: 10
- Responsible: Bob, David …
- Link: https://github.com/cap-js/cds-dbs/issues/965
- Decision:


## 2025-01-13

### what about the regression in cds.ql?

- Duration: 10
- Responsible: Daniel
- Link: https://github.com/cap-js/cds-dbs/issues/968
- Decision: technically incompatible but wont fix → explanation in issue

### ABAP SQL Service as secondary connection; what/where to do what?

- Duration: 20min
- Responsible: Patrice
- Link: https://github.com/cap-js/cds-dbs/pull/936
- Decision: add new `abap` service in `cds.requires` section (with creds) and try to fire queries against the "external" service
after connecting to it via `cds.connect.to`

## 2024-10-30

### path expressions within infix filters

#### **Problem:**
OData queries may lead to queries like:
```cds
SELECT from Authors where exists books[genre.name = 'Thriller']
```
We generally reject path expressions within infix filter conditions… 

In [this POC](https://github.com/cap-js/cds-dbs/pull/875) the subquery for the `exists books` is enriched
with the filter condition (`genre.name = 'Thriller'`):
```cds
SELECT from Authors as Authors where exists (
  SELECT 1 from Books as books where books.author_ID = Authors.ID AND genre.name = 'Thriller'
)
```
→ This query is then again transformed by `cqn4sql` to get the proper joins in the sub-select
→ This approach is a quick-win to enable the queries which used to be working with cds7 (due to native hana assocs)

→ There is a better approach, which probably performs better. The initial query could be re-written to:

```cds
SELECT from Authors where exists books[exists genre[name = 'Thriller']]
```

This concept of pre-pending `exists` predicates before path expressions and re-writing them into filter conditions could generally
be applied to path-expression in `where` clauses, see the next section.

#### **Another Problem and further optimizations**:
Given this query:
```cds
SELECT from Authors where books.title LIKE '%Potter%'`
```
will return the same `Authors.ID` multiple times for each `Harry Potter` book → We get the same ID 7 times…

It is safe to say that a path expression (especially following a `to-many` association) implies an `exists` semantic.

The above query is better expressed as
```cds
SELECT from Authors where exists books[title LIKE '%Potter%']
```
as this will match an author only once, even if this author has multiple books which would satisfy the condition.

So we could re-write the initial query and prepend the `exists` predicate in front of the path expression and re-write the condition into
a filter for the assoc following the exists.

- It is not trivial to do so, what about
```cds
SELECT from Authors where toLower( books.title ) LIKE '%potter%'
```
- → the query could be re-written to
```cds
SELECT from Authors where exists books[ toLower(title) LIKE '%potter%' ]
```

is this worth the effort?


### db.model

Ad-hoc services are depending upon undefined behaviors.

```
const db = await cds.deploy ('<filename>') .to ('sqlite::memory:')
```

### $count queries with assocs?

- <http://localhost:4004/admin/Authors?$filter=books/$count%20ge%201> leads to

```json5
{
  "func": "count",
  "as": "$count",
  "args": [
    {
      "ref": [
        "books" // assocs are not allowed as values for expressions
      ]
    }
  ]
}
```

→ Maybe construct a subquery and count returned rows


## 2024-10-28


### Unified UPSERT PR

- https://github.com/cap-js/cds-dbs/pull/425

### `DELETE` and `UPDATE` without `where` clause

- Have a look at https://github.com/cap-js/cds-dbs/pull/676.

### NOT IN as operator

### Go over open issues

- https://github.com/cap-js/cds-dbs/issues/788
- https://github.com/cap-js/cds-dbs/issues/811

## 2024-09-30

### Race Condition in `hana/stream.test.js`?

- <https://github.com/cap-js/cds-dbs/actions/runs/11037104131/job/30657165183?pr=798>

## 2024-08-25

### hana native types
hana-native types like hana.REAL, see internal issue
also related https://github.com/cap-js/cds-dbs/issues/769

→ accepted, to be supported with enxt version

### postgres specific connection issues
see internal issue + mail

→ seems like weird setup

### hdb/hana issue for streaming blob in and out within same transaction

https://github.com/cap-js/cds-dbs/pull/561

→ cdsnode bli created to implement a workaround

## 2024-04-15

## Enabling On-Premise Database Connections through the Cloud with New Proxy Configuration Feature in @cap-js/postgres

Federico has successfully developed a solution for connecting to an on-premise database through the cloud by using a socket as a proxy. This approach involves redirecting the database connection to the Cloud Connector via a destination service, thereby reaching the on-premise system without directly involving the Postgres connector. Federico suggests integrating the ability to specify a destination in the database configuration into the @cap-js/postgres package. This would allow the pg client to initiate a socket connection based on the destination, rather than the standard hostname and port configuration.

- Duration: 15 min
- Responsible: POs
- Link: https://github.com/cap-js/cds-dbs/issues/523#issuecomment-2045517520
- Decision: see https://github.com/cap-js/cds-dbs/issues/523#issuecomment-2056931479


### very deeply nested expand queries as result of a PUT

see test 'PUT delete deep composition must not affect other same level composition in response' in runtime: `cds/tests/_runtime/odata/__tests__/integration/complexAssociationsAndCompositions.test.js`

→ A huge CQN is produced which leds to a hung up SQL Service, probably due to `cqn4sql` not terminating.

- Duration: 15 min
- Responsible: Lars / Patrice
- Link: https://github.com/cap-js/cds-dbs/pull/576
- Decision: This must be handled already by `deep-queries.js`, we should not construct a query like this. However, we could use recursive queries for models like this to push down the handling of the nested data to the database. This will require some more effort.

### deep search

https://github.com/cap-js/cds-dbs/pull/252

- Duration: 10 min
- Responsible: Johannes
- Decision: Now that we have `@cap-js/hana`, we could make use of this feature → DO IT

### quoted mode

- Duration: 10 min
- Responsible: Johannes
- Decision: We will add a quoted mode.

## 2024-03-18

### Support deep delete for queries like:

```js
await cds.delete({ ref: [E.name], as: 'a' }).where(`value1 < 10`)
         .where({ 'not exists': cds.read(E, ['1']).alias('b').where('b.value1 = a.value1 AND b.value2 >= 10')})
```

- Duration: 10 min
- Responsible: Johannes
- Link: snow ticket
- Decision: Children should be deleted; Johannes will build a test for this. Was this supported before??
→ https://github.com/cap-js/cds-dbs/pull/571
→ according to issue creator, it worked before.


### `array of` - who normalizes to `[]`?
At the moment, this is done by the protocol adapter.
However, that should be solved by the database. Can compiler generate a default value?

- Duration: 10 min
- Responsible: All
- Link: https://docs.oasis-open.org/odata/odata-json-format/v4.01/odata-json-format-v4.01.html#_Toc38457755
- Decision:
  + Ask Ralph how this is represented in ODATA → Johannes
  + `default` values for arrayed type → spec meeting → Patrice

### AFC Incoming Issues

- Duration:
- Responsible:
- Link:
- Decision:

### use compilers keywords via cds (cds needs to export `postgres` and `hana` keywords like it does for `sqlite`)

- Duration: 10 min
- Responsible: Patrice
- Link: https://github.com/cap-js/cds-dbs/pull/526 && https://github.com/cap-js/cds-dbs/pull/525
- Decision:

### Parameterized views

- Duration: 30 min
- Responsible: Bob & Patrice
- Link: https://github.com/cap-js/cds-dbs/pull/488
- Decision:
  * Compiler removes beta and allows views with params
  * document limitations in runtimes (Write operations, Deep operations...) → Johannes
  * sync with java RT: what do they support? → also sync on documentation → Patrice
  * alternative for `sqlite`? → **Bob**
  * → We could use session variables for each view and use them whereever the parameters are followed

### Whats the state of `Deep UPDATE loses track of relationships`
- Duration: 5 min
- Responsible: all
- Link: https://github.com/cap-js/cds-dbs/issues/411
- Decision: → Not so bad, old DB behaves alike. We create children without parents in the worst case.

## 2024-03-11

### search with aggregations

- Duration: 10 min
- Responsible: Patrice / Lars
- Link: https://github.com/cap-js/cds-dbs/pull/524
- Decision: we need to do it that way. Those queries are e.g. used in sflights analytical list page.

### make cds.infer work with joins

- Duration: 10 min
- Responsible: Bob & Patrice & Daniel
- Link: https://github.tools.sap/cap/cds/pull/3971/files#diff-db08970c1dd2813413de0f2569564d2358c6df1eb227813652bce2cb09dc1b8a
- Decision: Close [PR](https://github.tools.sap/cap/cds/pull/3971/files#diff-db08970c1dd2813413de0f2569564d2358c6df1eb227813652bce2cb09dc1b8a), we do not set the `target` to the first arg of the join args, but use a generic cds.entity as prototype → **Johannes**

### How to handle [postgres issues](https://github.com/cap-js/cds-dbs/issues?q=is%3Aissue+is%3Aopen+label%3Apostgres)

- Duration: 5 min
- Responsible: all
- Decision:
  + We can't help everyone in every scenario, it is okay if issues stay open for a while. 
  + during reCAP we can suggest a technical committee, including externals especially for PG. → Meet regularly and sync on community, features, issues, … → **Patrice**

### reCAP Session(s)?

- Duration: 5 min
- Responsible: all
- Decision: Mail to Sebastian → we want a 40 minute timeslot for promoting the new dbs → **Patrice**

### Add pool configuration to `/docs`?

- Duration: 5 min
- Responsible: all
- Link: https://github.com/cap-js/cds-dbs/issues/423#issuecomment-1914588468
- Decision:
 + Find better default max pool size for postgres and align with other dbs
 + Update troubleshooting docs re pool timeout error messages, **Steffen** / **Sebastian**

## 2024-03-04

### Automatically keep dependencies up2date

- Duration: 5 min
- Responsible: Johannes
- Link: https://github.com/cap-js/cds-dbs/pull/490
- Decision: Do it → https://github.com/cap-js/cds-dbs/pull/495


