The standard grammatical structure for an sf cli command is 

```<topic> <action> <resource> [flags]```

Each of these taxonomical elements has its own rules but in all cases, the most important rule is that the command structure feels consistent: break other rules if needed to achieve that goal.

Minimize the levels of subtopic nesting. The more nesting, the more difficult it is for the user.  A good rule of thumb is that a topic or subtopic should have between 5 - 8 child subtopics or commands (combined). 

### Command General Guidelines

* Commands should be humanly comprehensible. The general user should understand what will happen by reading the command.



# Topics
The top level topic is a collection or “bucket” of commands within the Salesforce CLI. Topics are **nouns** that focus on a single product, Salesforce concept or feature. We recommend you use the most specific possible noun to cover the anticipated scope of the plugin, but this is not a fixed rule.  

### Guidelines
* Topics are Nouns.
* Be specific. Topic name should be unique and concise. Most often this is a company or product name.
* Avoid acronyms unless they are commonly known industry standard terms
* Hyphenate the topic (no camel case or spaces) 
* Use the singular version of the topic as the default when possible
    * When both are needed/helpful add the plural as an alias
* Topic and command names are lowercase.

### Good Examples

* `apex` [Salesforce Feature]
* `lightning` [Salesforce Feature]
* `org` [Salesforce Feature / common Salesforce term]
* `project` [Salesforce Feature / common Salesforce term]
* `slack`
* `heroku`

### Exceptional Examples (do we even publish this)

* `cmdt` [Salesforce Feature]
    * cmdt is an exception, because it is not an industry standard acronym but a Salesforce Community recognized acronym for Custom Metadata Type.

### Bad Examples
* `tsm` (Tableau Service Manager)
    * tsm is not an non-industry standard acronym. It does not rise to the level of a Salesforce Community recognized term or acronym as an exception.
* `analytics`
    * Analytics is too generic and will/already overlaps with other analytics services on the Salesforce platform. A better example would be `crm-analytics` as is the proper noun for their plugin. 
* `scanner`
    * “Scan” refers to a broad set of actions in the software industry and is not specific enough for a top level command topic.
    * Commands should be humanly comprehensible to the user 
    * A better example would be `code-analyzer` which references the Salesforce product name.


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

# Resources
Resources are optional. Resources qualify the preceding action as needed.  For example, in the command `sf apex generate class` the resource class qualifies what the command apex topic will generate. In addition `sf org login jwt` the resource jwt is the login type.

### Guidelines

* Resources are nouns
* Resources are optional

### Good Examples

* `sf org login jwt`
* `sf org login web`
* `sf apex generate class`
...

# Flags 