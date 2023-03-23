# Actions
Actions define tasks in the developer workflow. They can either act on a topic or subtopic. It is important that actions are as consistent as possible even across topics. For example, sf apex create class and sf lightning create class or sf project deploy and sf slack-app deploy. In this example, the topic and possibly even the resources and flags may change but the command is the same. 

For this reason, we created a list of commonly used actions are listed here: [sf  command common actions](Design-Guidelines-Common-Actions). 

### Guidelines 
* Actions are verbs
* Keep actions as short and precise as possible
* Every CLI command is required to have a primary, action.
* Commands may have secondary clarifying actions 
    * Example: `sf project deploy start`
    * Example: `sf org alias set`
* ~~Commands with secondary clarifying actions the top-level action may act as an alias for the most common sub-command.~~

### Good Examples
* `sf apex generate class`
* `sf apex run test`
* `sf org login web`
* `sf project deploy start`
    * sub-action of start clarifies the primary action category
*  `sf org alias set my-scratch-org=test-sadbiytjsupn@example.com`
    * sub-action of start clarifies the primary action category