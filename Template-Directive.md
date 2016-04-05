Parameters that you can pass to `Template` directive:

* `-Description` - associate a descriptive string with the resulting Stack.
* `-Version` - by default the template version string `2010-09-09` is emitted but can override this
* `-Metadata` - you can provide an optional dictionary object to attach arbitrary meta data to the stack, including nested arrays and dictionaries.
* `-JSON` - transforms the returned Template obeject to CloudFormation JSON
* `-Compress` - augments the `-JSON` output flag to compress the resulting JSON output, stripping out insignificant whitespace


For more complete details see [Directive_Template](Directive_Template).
