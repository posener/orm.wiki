After generating an the ORM code, you will have an ORM package, for instance `modelorm`, nested in the original model's package.
Let's see how to use it.

First, we should create a connection instance. There are two ways of doing so.

The short way to create a connection is to use `modelorm.Open` with to a dialect and address.

```go
m, err := modelorm.Open("sqlite3", ":memory:")
if err != nil {
  panic(err)
}
```

For sharing a connection between several models, use the `modelorm.New` which receives the dialect name and a `orm.DB` interface, which is implemented by `*sql.DB`.

```go
db, err := sql.Open("sqlite3", ":memory:")
  if err != nil {
  panic(err)
}
m, err := modelorm.New("sqlite3", db)
if err != nil {
  panic(err)
}
```

This object implements the `modelorm.API` interface, interface which is unique to the given `model` type.
Let's go over the API features, and investigate what can we do next.


```go
type API interface {
  Close() error
  Create() *CreateBuilder
  Select() *SelectBuilder
  Insert() *InsertBuilder
  Update() *UpdateBuilder
  Delete() *DeleteBuilder
  Logger(Logger)
}
```

`Close` is used to close the underlying database connection.
`Logger` is used to set logging for the ORM package. it receives an `fmt.Printf`-like function, so you can enjoy it with any logging library of your choice.

All other functions, return a "builder" object. Those builder objects are used to build an SQL query with model-specific functions. internally they save the configuration n a "params" object, which eventually is used to construct the SQL query.
The "builder" objects have configuration functions, that modify the "builder" object and return it. So according to the programmer's convinence, they could be chained or called sequentially.

Chaining:
```go
models, err := modelORM.Select().SelectName().Where(modelorm.WhereName(orm.OpNe, "Doug)).Query()
```

Sequential calls:
```go
sel := modelORM.Select()
sel.SelectName()
sel.Where(modelorm.WhereName(orm.OpNe, "Doug))
models, err := sel.Query()
```

As can seen above, the `Query` object does not return a "builder" anymore, it interacts with the database and returns a response.