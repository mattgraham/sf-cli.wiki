This is a growing list of core Salesforce CLI actions. The more unified we can be with this vocabulary the more consisent the CLI will feel to the end user.

| Action | Description | Example |
| :--- |:--- |:--- |
|`alias`|??We are treating this as a topic/subtopic more than an action|`sf org alias set`|
|`assign`|Associate something with user|`org assign permset`|
|`clone`|Clone from remote server|`sf org clone sandbox`|
|`create`|Create a new resource externally on the server. |`sf org create sandbox`|
|`delete`|Delete a resource externally on the server.|`sf org delete scratch`|
|`deploy`|Deploy local source code to an environment|`sf project deploy start`|
|`describe`|??|`sf sobject describe`|
|`display`|Outputs more extensive information, such as multiple tables, long text, etc.|`sf org display -o`|
|`execute`|You `run` tests, but `execute` code. |`sf apex execute`|
|`export`|Export data from an org and or data store to one or more local files.|`sf data export tree`|
|`generate`|Generate file/folder scaffolding on the local machine. |`sf apex generate class`|
|`get`|Retrieve and display a single record.|`sf data get record`|
|`import`|Import data into an org and or data store.|`sf data import tree`|
|`insert`|??|`sf cmdt insert record`|
|`install`|Adding external resource to local sf|`sf plugin install`|
|`link`|Links an resource into the CLI for development.|`sf plugin link`|
|`list`|Outputs single column of data or name/value pairs|`sf org list`|
|`log`|Log output for an environment|`sf org log`|
|`login`|Commands to log in to an environment|`sf org login web`|
|`logout`|Commands to log out of an environment|`sf org logout`|
|`open`|Open an environment in a web browser.|`sf org open`|
|`promote`|?? Advance resource in ... (pipeline/package..)|`sf package promote`|
|`publish`|??Publish an Experience Builder site to make it live.|`sf community publish`|
|`query`|Execute a data store query.|`sf data query start`|
|`report`|Check the status of a deploy operation.|`sf project deploy report`|
|`resume`|Continue job previously started. (All jobs with resume will be given id)|`sf project deploy resume`|
|`retrieve`|Retrieve local source code from an environment|`sf project retrieve start`|
|`run`|You `run` tests, but `execute` code. |`sf apex run test`|
|`set`|Set local or global configuration variables|`sf org alias set`|
|`tail`|Stream log output|`sf org log tail`|
|`unset`|Unset local or global configuration variables|`sf org alias unset`|
|`uninstall`|Removing external resource to local sf|`sf plugin uninstall`|
|`unlink`|Unlinks an resource into the CLI for development.|`sf plugin unlink`|
|`update`|Get most recent version of resource|`sf plugins update`|
|`upsert`|Update existing data if exists, and insert a new if doesn't|`sf data upsert bulk`|
|`validate`|Confirming something with remote data|`sf project deploy validate`|
|`which`|??Show which resource version is installed and where|`sf plugin which`|

### Do we still need
| Action | Description | Example |
| :--- |:--- |:--- |
|`audit`|??|`dev audit messages `|
|`convert`|??|`dev convert messages `|
|`inspect`|?? can we use display?|``|
|`store`|??|``|
|`verify`|?? Verify vs Validate|``|
