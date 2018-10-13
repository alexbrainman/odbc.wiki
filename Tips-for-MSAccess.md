# Some tips using MSAccess

## URI to connect

```go
mdb := "c:/my/path/mybdd.mdb"
conn := fmt.Sprintf("DRIVER={Microsoft Access Driver (*.mdb, *.accdb)};DBQ=%s;", mdb)
db, err := sqlx.Open("odbc", conn)
```

## Memo > 256c

It's currently not possible to write more than 256 chars on a Memo field
https://github.com/alexbrainman/odbc/issues/106 

The workaround is to add by small chunks (`update mytable set memo=memo+? where...`)

## Random connect error

On some system I had this error, randomly: `SQLDriverConnect:` without any detail.
The workaround was to prevent db connection pooling
`db.SetMaxIdleConns(0)`

https://github.com/alexbrainman/odbc/issues/123 

_please correct my bad english writing_