## Install Module(s)

The easiest and quickest way to get started with this PowerShell module is to install it from the [PowerShell Gallery](https://www.powershellgallery.com/packages/AwsCfn).  Make sure you also have the [AWS Tools for Windows PowerShell](http://aws.amazon.com/powershell/) installed as well (which you can pull from the Gallery as well):

```powershell
## If you don't already have the AWSPowerShell module...
Install-Module -Name AWSPowerShell

## Install this AWS CFN tools module
Install-Module -Name AwsCfn
```

## Write a Template Script

To take full advantage of the power that you gain by using AwsCfn, you should author your templates in the [PowerShell ISE](https://technet.microsoft.com/en-us/library/dd315244.aspx) (Integrated Scripting Environment), or a similar PS editor that provides IntelliSense and other editing assistive features. 

In a PowerShell session, you should import the AwsCfn module, so that its cmdlets are available:

```powershell
Import-Module AwsCfn
```

Start your template with the `Template` directive, giving it a description and a template block:
```powershell
Template -Description "My first CFN template" {
  ## Template block
}
```

Within the template block, you can specify any of the template section directives that comprise the CloudFormation [template anatomy](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html):
* `Parameter`
* `Mapping`
* `Condition`
* `Resource`
* `Output`

For example, the following simple template only describes a single resource, an IAM User:

```powershell
## Template "Sample1.ps1"
ipmo AwsCfn

Template -Description "My first CFN template" -JSON {
    Resource "iamUser" AWS::IAM_:User
}
```

To create a new CFN stack based on this template, from the same directory where this template is saved in a file named `Sample1.ps1`, you would execute:
```powershell
New-CFNStack -StackName "Sample1" -TemplateBody (.\Sample1.ps1) -Capability CAPABILITY_IAM
```

