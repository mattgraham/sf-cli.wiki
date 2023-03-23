This is a growing list of core Salesforce CLI actions. The more unified we can be with this vocabulary the more consisent the CLI will feel to the end user.

| Action | Description |
| --- | --- |
| `create` | Create a new resource externally on the server. |

**```delete```** Delete a resource externally on the server.
**```generate```** Generate file/folder scaffolding on the local machine. ie `sf apex generate class`

**`deploy`** Deploy local source code to an environment
**`retrieve`** Retrieve local source code from an environment

...

* The core Salesforce CLI commands typically use these standard command names where appropriate:
    * `create`, `update`, `insert`, `upsert`, `delete`: Standard CRUD verbs
    * `get`, `set`, `unset`: For variables (config, environment) 
    * `describe`: Describe an object, etc. 
    * `list`: Outputs single column of data or name/value pairs
    * `display`:  Outputs more extensive information, such as multiple tables, long text, etc.
    * `run`, `execute`:  You _run_ tests, but _execute_ code. 