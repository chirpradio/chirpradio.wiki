## In attendance

Feihong, Kumar

## Questions to Kumar

I focused on these two questions:

- Would it make more sense to do the export of the NML file using the data in DJDB?
- Would it make more sense to do artist disambiguation using the data in DJDB?

Unfortunately, the answer to both of these questions is no. The GAE datastore used for DJDB is not a traditional database, so it has some unusual weaknesses. In particular, queries that ask for a lot of rows at once will time out before completion. That means it is not practical to get the full set of rows for any table on demand. This means that the master database has to be the one sitting on the filesystem of the Linux server.

I also asked him this question:

**Besides the previous list of items above, what else does the import process do?**

We didn't have time to go into any detail, but Kumar feels that there is enough additional logic in the import process that we wouldn't want to scrap it.

## Kumar's recommendations


