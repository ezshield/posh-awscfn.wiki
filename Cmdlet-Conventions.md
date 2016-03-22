The `posh-awscfn` PowerShell module contains a number cmdlets that form the vocabulary used to craft CloudFormation (CFN) Templates.

All of the cmdlets have two forms, the *normative* form which conforms with the PowerShell convention of `*<verb>*-*<noun>*`, and the *diminutive* form which is more succinct and helps to define a more natural, declarative convention.  The diminutive forms are simply aliases for the normative forms.

| Normative | Diminutive | Description
|-----------|------------|-------------
| `New-CfnTemplate`  | `Template`  | Starts the definition of a template document.
| `Add-CfnParameter` | `Parameter` | Adds a Parameter to the parent template document.
| `Add-CfnMapping`   | `Mapping`   | Adds a Parameter to the parent template document.
| `Add-CfnCondition` | `Condition` | Adds a Parameter to the parent template document.
| `Add-CfnResource`  | `Resource`  | Adds a Parameter to the parent template document.
| `Add-CfnOutput`    | `Output`    | Adds a Parameter to the parent template document.


