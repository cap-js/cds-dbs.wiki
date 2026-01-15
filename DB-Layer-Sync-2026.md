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
