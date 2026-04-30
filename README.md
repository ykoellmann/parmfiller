# parmfiller

JetBrains Rider plugin · v2.0.1

Fills parameterized SQL statements with values from the Rider debugger — one click, ready to paste.

## What it does

When debugging a query like:

```sql
SELECT * FROM Orders WHERE Id = @id AND Date > @date
```

parmfiller copies the filled version to your clipboard:

```sql
SELECT * FROM Orders WHERE Id = 42 AND Date > '2024-06-30-14.45.12.000000'
```

## Usage

1. Set a breakpoint where your SQL and parameter object are in scope
2. In the debugger variables panel, select the SQL string node and the parameter object node
3. Right-click → **Evaluate Parm Variable**
4. The filled SQL is now in your clipboard

## Supported types

| Type | Output |
|------|--------|
| `int`, `long`, `short`, `decimal`, `double`, `float` | raw number |
| `string`, `char` | `'value'` |
| `bool` | `1` or `0` |
| `DateTime`, `DateTimeOffset` | `'yyyy-MM-dd-HH.mm.ss.SSSSSS'` |
| `Guid` | `'value'` |
| `null`, `DBNull` | `NULL` |

## Requirements

- JetBrains Rider 2026.1+
- Parameter object must expose `Key` / `Value` child nodes in the debugger tree

## License

MIT