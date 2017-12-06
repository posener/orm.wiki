The `orm` package is creates functions for communicating with database, according to a specific model.
This model, is a Go struct. It's fields are translated to SQL columns.

Current supported field types:

- [x] int, int32, int64
- [x] float, float32, float64
- [x] string, []byte
- [x] bool
- [x] time.Time
- [x] Other structs that are composed from those fields

The default SQL column type for each field is according to the chosen SQL backend.
Different SQL dialects might result in different SQL column type.

# Customize fields properties

The columns properties can be overridden with Go struct field tags.
The `orm` command line will consider the `sql` keyword in the tag of any field.

For example:

```go
type Person struct {
  Name string `sql:"<tags for orm command line>"`
  Age  int
}
```

`orm` is using the standard go tagging convention:

- Multiple properties can be separated with a semicolons (`;`) inside the quotes.
- A property may be a key-value pair, separated with colons (`:`).
- A property may contain the space character.

## Supported Tags

The supported tags are shown in [ParseTags](https://github.com/posener/orm/blob/master/common/tags.go#L32) function.

- `type`: Type of SQL column.
- `primary_key`/`primary key`: Is the field a primary key. (can be given to multiple fields in the same struct)
- `not null`/`not_null`: Field is not allowed to be null.
- `auto_increment`/`auto increment`: Apply auto increment for this column.
- `unique`: Each row in this column must be unique.
- `default`: Give a default value for this field.

## Embedded types

The usage of embedded Go fields in a struct will result in extending their parent's columns.
For example, the table of struct `Employee` in the following example:

```go
type Employee struct {
	Person
	Salary int
}

type Person struct {
	Name       string
	Age        int
}
```

will result in a table with three columns: "name", "age" and "salary".
