The standard grammatical structure for the [core Salesforce-provided commands](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference_unified.htm) is:

```<topic> <action> <resource> [flags]```

Each of these taxonomical elements has its own rules but in all cases, the most important rule is that the command structure feels consistent: break other rules if needed to achieve that goal.

Minimize the levels of subtopic nesting. The more nesting, the more difficult it is for the user.  A good rule of thumb is that a topic or subtopic should have between 5 - 8 child subtopics or commands (combined). 

In addition to the specific naming guidelines for commands and flags already described, core Salesforce CLI commands follow these general naming guidelines.  

* Be consistent.
  * Especially across commands in the same topic.
  * Use common Salesforce, software development, and CLI terms.
* Be descriptive.
  - Command and flag names should provide insight on their functionality or intent.
  - Names should be expressive and identifying without being wordy.
  - Avoid names that are unique, terse, slang, clever, or “cute”.
  - Abbreviate only when necessary, such as:
    - When a term is exceptionally long or the short name is more common than the long name. 
    - The abbreviation is a common, well-known Salesforce term, such as org.
  - Consider Salesforce newbies and non-native English speakers and use simple and direct naming.
* Respect the user's intuition.
* Names should be predictable and memorable.
* Tailor to your user and their role: Salesforce admin or developer, ISV, subscriber, or even general DevOps with no Salesforce experience.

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
Flags–sometimes called options–provide specific values for a single execution of the command. 

We highly discourage flags that branch the behavior of the command based on a value. For simplicity and ease of use, every command should perform one distinct task. The command's flags can modify how that task executes, but the flags shouldn't change the command's fundamental nature.

When creating a flag that accepts multiple values, design the flag so that users specify it multiple times rather than once with a comma-separated list of the values. For example, `--metadata` accepts multiple values and users run the command this way:

`sf project deploy --metadata ApexClass:MyClass --metadata ApexClass:MyOtherClass`
  
And not this way:
  
`sf project deploy --metadata ApexClass:MyClass,ApexClass:MyOtherClass`


### Guidelines
* Flags can either accept a value or switch a specific behavior on or off.
* Flags are prefixed with double dashes, such as --filename, and optional single-letter names prefixed with one dash, such as -f.  
* We recommend that all long flag names are lowercase and use kebab-case (as opposed to camelCase or PascalCase) so that your commands are consistent with the rest of the Salesforce CLI.
* You can specify flags in any order as long as they come after the command. 
* JSON output of the command should not change based on the flags
* Avoid creating non-trivial subgroups of flags

Consider these ideas when naming your flag:

* For flags that accept a value, choose a long name that briefly describes the value, such as `--job-id`
* For flags of type Boolean, which alter the behavior of a command but don’t accept a value, choose a long name that briefly describes the flag’s effect, such as `--use-most-recent`.

We recommend using short names (single character) for any required flags to reduce the amount of typing the user has to do. Generally speaking, the short name should be the first letter of the flag name or the most dominant consonant in the name, such as `-i` for `--id` and `-c` for `--ignore-conflicts`.

Use PascalCase for the permissible values of option flags. For example, these are the permissible values for the `—test-level` flag of `sf deploy metadata`:  `NoTestRun`, `RunSpecifiedTests`, `RunLocalTests`, `RunAllTestsInOrg`.

The core Salesforce CLI commands use these flag naming patterns:

* ID values
  * Short name: `-i`
  * Long name: The type of ID, such as `--testrun-id`
* File paths
  * Short name: `-f`
  * Long name: The type of file, such as `--csv-file` or `--definition-file`
* Directory paths
  * Short name: `-d`
  * Long name: The type of directory, such as `--output-dir` or `--source-dir`
* Names
  * Short name: `-n`
  * Long name: The type of name, such as `--field-name`

Finally, these are reserved flag names:

- `--help` and `-h`
- `--version` and `-v`
- `--json`

# Argument Guidelines

The core Salesforce CLI commands avoid the usage of positional arguments and instead opt for flags, which are more specific and don't depend on the user providing them in the correct order.