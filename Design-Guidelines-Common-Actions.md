We recommend that you use these core Salesforce CLI actions when possible. Consistent vocabulary creates a consistent user experience and reduces the cognitive load for Salesforce CLI users. 

| Action | Description | Example |
| :--- |:--- |:--- |
|`alias`|:question: We are treating this as a topic/subtopic more than an action|`sf org alias set`|
|`assign`|Associate something with the user.|`sf org assign permset`|
|`clone`|:question: We don't currently use this action in `sf`. (Clone something from a remote server.)|No current example|
|`create`|Create a new resource on a remote server. |`sf org create sandbox`|
|`delete`|Delete a resource from a remote server.|`sf org delete scratch`|
|`deploy`|Deploy local source code to an environment.|`sf project deploy start`|
|`describe`|Get information that describes a resource, such as metadata about a standard object. |`sf sobject describe`|
|`display`|Output more extensive information, such as multiple tables, long text, and so on.|`sf org display`|
|`execute`|:question: We don't currently use this action in `sf`. (You `run` tests, but `execute` code.)|No current example|
|`export`|Export data from an org or data store to one or more local files.|`sf data export tree`|
|`generate`|Generate files on the local computer for scaffolding new code, such as Apex classes. |`sf apex generate class`|
|`get`|Retrieve and display a single record.|`sf data get record`|
|`import`|Import data into an org and or data store.|`sf data import tree`|
|`insert`|:question: Insert a record. |`sf cmdt insert record`|
|`install`|Adding external resource to local sf|`sf plugin install`|
|`link`|Links an resource into the CLI for development.|`sf plugin link`|
|`list`|Outputs single column of data or name/value pairs|`sf org list`|
|`log`|Log output for an environment|`sf org log`|
|`login`|Commands to log in to an environment|`sf org login web`|
|`logout`|Commands to log out of an environment|`sf org logout`|
|`open`|Open an environment in a web browser.|`sf org open`|
|`promote`|:question:  Advance resource in ... (pipeline/package..)|`sf package promote`|
|`publish`|:question: Publish an Experience Builder site to make it live.|`sf community publish`|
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
|`which`|:question: Show which resource version is installed and where|`sf plugin which`|