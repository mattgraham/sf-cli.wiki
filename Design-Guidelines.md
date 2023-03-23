# SF Command Line Interface Guidelines

An introduction to the new Salesforce CLI, and the whos, whats, and whys behind it. 

The purpose of this document is to outline the high-level design principles and guidelines for the Salesforce CLI. The outcome will be a guide that will help you create a consistent, approachable, opinionated, and human-readable CLI in keeping with our Salesforce Developer Tools Principles.

It is our vision that interactions with our CLI commands should, “just make sense.” Although we know there are an uncountable number of scripts using these commands each and every day, we designed the CLI to put the user first. In time your understanding of each design pattern will allow you to write commands for the first time without visiting the docs and with confidence because of the consistent patterns. 

It is our recommendation that all plugins follow our core plugin style guidelines and if you hope to be bundled with core SF, it is our requirement. Your users don't need to learn a new naming system each time they adopt a new plugin. This document will help with naming, command structure best practices, flags, and more.

In addition to the specific naming guidelines for topics, commands and flags, core Salesforce CLI commands follow these general guidelines.  

* **Be Consistent**
    * We have developed a common language around Salesforce software development, and CLI terms to help lower the bar to software development. 
    * We will use industry-standard terms and concepts as to unify developers everywhere. 

* **Names should be predictable, human understandable and memorable**
    * The user should have not have to search redit to understand what an action or resource is.
* **Prefer the human**
    * Although it is important to consider the numerous scripts written to complete tasks we have chosen to prefer the developer and their work flows first.
    * Consider all users and their roles: Salesforce admin or developer, ISV, subscriber, or even general DevOps with no Salesforce experience.
* **Be descriptive**
    * Commands and flag names should provide insight into their functionality or intent.
    * Names should be expressive and identifying while being concise.
    * Avoid names that are non-industry standard, unique, terse, slang, clever, or “cute”.
    * Abbreviate only when necessary (unless already industry-standard)

- [Command Structure](Design-Guidelines-Command-Structure)
- [Topic](Design-Guidelines-Command-Structure#Topic)
- [Action](Design-Guidelines-Command-Structure#Action)
- [Resource](Design-Guidelines-Command-Structure#Resource)
- [Flags](Design-Guidelines-Command-Structure#Flags)
- [Flags](Design-Guidelines-Command-Structure#Arguments)
- [Command Patterns](Design-Guidelines-Command-Patterns)
- [Interactivity](Design-Guidelines-Interactivity)