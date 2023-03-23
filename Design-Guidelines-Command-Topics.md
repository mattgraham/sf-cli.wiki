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

