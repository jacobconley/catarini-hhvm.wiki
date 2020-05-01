The Catarini config is expected to be in `config/catarini.toml`, relative to the root directory which contains `.hhconfig`.  

TOML
====

The config is written in [TOML](https://github.com/toml-lang/toml), which is a great config format that's simple, readable, and unambiguous.  See [its README](https://github.com/toml-lang/toml#user-content-example) for examples and a detailed spec.  

Options will be defined below like this:
`name = <type> (default value, or "Optional")`

Options
====

Database
---

Databases are defined in the `database` table array, with the following parameters:

```
[[database]] 
name        = <string> (Optional) 

host        = <string>
port        = <int> (3306) 
database    = <string>
user        = <string> 
password    = <string> 
```

Projects with only one database connection can simply omit the `name` parameter in the config, and use `$C->db()` to get the database instance.  Projects with multiple database connections can define a name for the different db configs and use `$C->db('name')` to get the right instance.  `$C->db()` will always return the first connection in the list.  

Currently the only supported type is **MySQL**, as this is the only database which the HHVM team has implemented asynchronously.  If we expand this in the future, expect a `type = ...` parameter.  




