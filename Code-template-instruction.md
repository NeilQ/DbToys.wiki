### Text Template
DbToys use [scriban](https://github.com/scriban/) as text template.

* See the [Language](https://github.com/scriban/scriban/blob/master/doc/language.md) document for a description of the language syntax.
* See the [Built-in functions](https://github.com/scriban/scriban/blob/master/doc/builtins.md) document for the list of the built-in functions.
* See the [Sample templates](https://github.com/NeilQ/DbToys/blob/master/src/DbToys.Core/Database/Table.cs) for your reference.

Also, there's some extra customized string functions:
>* string.to_camal_case
>* string.to_pascal_case
>* string.to_snake_case
>* string.to_singular
>* string.to_plural
>* string.to_kebab_case

### Global Templates
The global templates will be appended to the start of the other templates. 

### Define output filename
The output filename must defined in the template file.
```
{{~ filename = (table.clean_name | string.to_pascal_case | string.to_plural) + ".cs" ~}} 
```

### Injected variable
- [table](https://github.com/NeilQ/DbToys/blob/master/src/DbToys.Core/Database/Table.cs)
