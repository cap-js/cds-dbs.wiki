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

### Review/Discuss `Pluggable DB`

- Duration: ?
- Responsible: Bob

### Review/Discuss`resolveView`

- Duration: ?
- Responsible: All

### Review INSERT SQL statements

- Duration: 30min
- Responsible: Bob
- Link:
- Decision:

<details>
<summary>example SQL statement</summary>

```sql
INSERT INTO
  cds_xt_Jobs (
    ID,
    status,
    service,
    op,
    error,
    result,
    createdAt,
    modifiedAt
  )
WITH
  SRC AS (
    SELECT
      ? AS JSON
    FROM
      DUMMY
    UNION ALL
    SELECT
      TO_NCLOB (NULL) AS JSON
    FROM
      DUMMY
  )
SELECT
  NEW.ID,
  (
    CASE
      WHEN "$.STATUS" IS NULL THEN 'QUEUED'
      ELSE NEW.status
    END
  ),
  NEW.service,
  NEW.op,
  NEW.error,
  NEW.result,
  (
    CASE
      WHEN "$.CREATEDAT" IS NULL THEN session_context ('NOW')
      ELSE NEW.createdAt
    END
  ),
  (
    CASE
      WHEN "$.MODIFIEDAT" IS NULL THEN session_context ('NOW')
      ELSE NEW.modifiedAt
    END
  )
FROM
  JSON_TABLE (
    SRC.JSON,
    '$' COLUMNS (
      ID NVARCHAR (20000) PATH '$["ID"]',
      "$.ID" NVARCHAR (2147483647) FORMAT JSON PATH '$["ID"]',
      status NVARCHAR (20000) PATH '$["status"]',
      "$.STATUS" NVARCHAR (2147483647) FORMAT JSON PATH '$["status"]',
      service NVARCHAR (20000) PATH '$["service"]',
      "$.SERVICE" NVARCHAR (2147483647) FORMAT JSON PATH '$["service"]',
      op NVARCHAR (20000) PATH '$["op"]',
      "$.OP" NVARCHAR (2147483647) FORMAT JSON PATH '$["op"]',
      error NVARCHAR (20000) PATH '$["error"]',
      "$.ERROR" NVARCHAR (2147483647) FORMAT JSON PATH '$["error"]',
      result NVARCHAR (2147483647) PATH '$["result"]',
      "$.RESULT" NVARCHAR (2147483647) FORMAT JSON PATH '$["result"]',
      createdAt TIMESTAMP PATH '$["createdAt"]',
      "$.CREATEDAT" NVARCHAR (2147483647) FORMAT JSON PATH '$["createdAt"]',
      modifiedAt TIMESTAMP PATH '$["modifiedAt"]',
      "$.MODIFIEDAT" NVARCHAR (2147483647) FORMAT JSON PATH '$["modifiedAt"]'
    ) ERROR ON ERROR
  ) AS NEW
```

</details>

--------------------
## Next Sync

### Join Relevant Path expressions everywhere

We could get path expressions like this for free:

```js
// Select all Books from an Author with a name that starts with 'Emiliy' that has written at least one book in the 'Drama' genre
select from Books where startswith( author[books.genre.name = 'Drama'].name, 'Emily' )
```

```sql
SELECT FROM bookshop.Books AS Books
  LEFT JOIN bookshop.Authors AS author
    ON author.ID = Books.author_ID
   AND EXISTS (
     SELECT FROM bookshop.Authors AS Authors
       INNER JOIN bookshop.Books AS books
         ON books.author_ID = $A.ID
       INNER JOIN bookshop.Genres AS genre
         ON genre.ID = books.genre_ID
     {
       1 AS dummy
     }
     WHERE genre.name = 'Drama'
       AND Authors.ID = author.ID  -- correlate outer join node "author" with the subquery
   )
{
  Books.title
}
WHERE startswith(author.name, 'Emily')
```

- Duration: 30min
- Responsible: Patrice
- Link: https://github.com/cap-js/cds-dbs/pull/1361
- Decision: 
