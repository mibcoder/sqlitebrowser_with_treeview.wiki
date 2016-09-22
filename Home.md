# What is new in this fork of sqlitebrowser?
I added a docking-window, which allow to visualize tables, which contain a tree-like structure. 
Take for instance the example from the sqlite3 documentation:

```sql
CREATE TABLE org(
  name TEXT PRIMARY KEY,
  boss TEXT REFERENCES org
) WITHOUT ROWID;
INSERT INTO org VALUES('Alice',NULL);
INSERT INTO org VALUES('Bob','Alice');
INSERT INTO org VALUES('Cindy','Alice');
INSERT INTO org VALUES('Dave','Bob');
INSERT INTO org VALUES('Emma','Bob');
INSERT INTO org VALUES('Fred','Cindy');
INSERT INTO org VALUES('Gail','Cindy');
```
The relationship between the records can now easily be viewed with the tree-structure viewer:

![3An image showing the above database in the tree-structure viewer.](blob/master/images/treestruc_example.PNG?raw=true)

![4An image showing the above database in the tree-structure viewer.](blob/wiki/images/treestruc_example.PNG?raw=true)

![5An image showing the above database in the tree-structure viewer.](wiki/images/treestruc_example.PNG?raw=true)

Welcome to the sqlitebrowser wiki!
