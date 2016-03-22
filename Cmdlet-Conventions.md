The `posh-awscfn` PowerShell module contains a number cmdlets that form the vocabulary used to craft CloudFormation (CFN) Templates.

All of the cmdlets have two forms, the *normative* form which conforms with the PowerShell convention of `*<verb>*-*<noun>*`, and the *diminutive* form which is more succinct and helps to define a more natural, declarative convention.  The diminutive forms are simply aliases for the normative forms.

| Normative | Diminutive | Description
|-----------|------------|-------------
| `New-CfnTemplate`  | `Template`  | Starts the definition of a template document.
| `Add-CfnParameter` | `Parameter` | Adds a Parameter to the enclosing parent template document.
| `Add-CfnMapping`   | `Mapping`   | Adds a Mapping to the enclosing parent template document.
| `Add-CfnCondition` | `Condition` | Adds a Condition to the enclosing parent template document.
| `Add-CfnResource`  | `Resource`  | Adds a Resource to the enclosing parent template document using the generic resource convention.
| <nobr>`Add-CfnOutput`</nobr>    | `Output`    | Adds an Output to the enclosing parent template document.
| <code>Add-Cfn<i>\<prd\></i>-<i>\<res\></i>Resource</code> | <code>Res-<i>\<prd\></i>-<i>\<res\></i></code> | Adds a Resource to the enclosing parent template document using the strongly-typed, resource-specific convention.
| `Use-CfnPseudoParameter` | `Pseudo` | Reference a CloudFormation *pseudo-parameter*.
| <code>Use-Cfn<i>\<func\></i>Function</code> | <code>Fn-\<func\></code> | Reference an Intrinsic Function.
| <code>Use-Cfn<i>\<func\></i>Condition</code> | <code>Fn-\<func\></code> | Reference an Intrinsic Condition Function.
| `Set-CfnResourceProperty` | `Property` | Adds a property to the enclosing parent resource.
| `Set-CfnResourceTag` | `Tag` | Adds a tag entry to the enclosing parent resource.


Here is a sample of these cmdlets in action forming a CFN template.

```FOOBAR
ipmo posh-awscfn

Template {

}
```
