# Nidoking

Go package providing string search and replacement with a focus on line operations.

```go
import "github.com/PaulioRandall/nidoking-go"

func Example() {
	columns := []string{
		"name",
		"level",
		"role",
	}

	values := []string{
		"Alice",
		"Bob",
		"Charlie",
	}

	s := nidoking.Lines(
		"SELECT",
		"	{{columns}}",
		"FROM",
		"	{{table}}",
		"WHERE",
		"	{{filter_column}} IN [{{q_marks}}]",
	).
		ListJoin("columns", ",", columns...).
		Inline("table", "players").
		Inline("filter_column", columns[0]).
		InlineRepeat("q_marks", ", ", "?", len(values)).
		String()

	fmt.Println(s)
	// Output:
	// SELECT
	//	name,
	//	level,
	//	role
	// FROM
	//	players
	// WHERE
	//	name IN [?, ?, ?]
}
```
