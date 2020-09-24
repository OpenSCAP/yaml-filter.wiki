### _Proposal for the subset to be supported by the OVAL yamlfilecontent test_

## Overview
This implementation is a subset of the intersection between [JSONPath](https://goessner.net/articles/JsonPath) and [YAML Path](https://pypi.org/project/yamlpath), and it focuses on addressing elements inside YAML files (node descriptors). The *querying* capabilities are limited to sequence slicing.

Example YAML structure:
```yaml
foo:
  - bar: &bar True
    first: First Bar
    second: 2
    arr: [1, 2, 3]
  - baz: False
    other_bar: *bar
    first: First Baz
    some.el/here: Delimiters...
    "bar's": 0
```

Example JSON structure:
```json
{
    "foo": [
        {
            "bar": true,
            "first": "First Bar", 
            "second": 2,
            "arr": [1, 2, 3]
        },
        {
            "baz": false,
            "other_bar": true,
            "first": "First Baz",
            "some.el/here": "Delimiters...",
            "bar's": 0,
        }
    ]
}
```

## Delimiters
Dot-notation (`.`) is the only supported notation to define *map key* path segments. Both *map key* and *sequence index* path segments could also be defined using square brackets (`[`, `]`). For *map key* and *map keys selection* segments both single (`'`) and double (`"`) quotes are supported, `['key']` is the same as `["key"]` and `['key',"other's key"]` is a valid path segment.

For example: `$.foo[0].bar` or `.foo[0]['bar']` or `['foo'][0].bar` or `foo[1]["bar's"]`.

## Special symbols
A path might be prefixed by a dollar sign and a dot (`$`, `.`), but this prefix is retained for compatibility with *JSONPath* and not mandatory. Implicit *document r        {
            "bar": true,
            "first": "First Bar", 
            "second": 2,
            "arr": [1, 2, 3]
        },
oot* is assumed unless the path explicitly starts with an *anchor* (`&...`) segment (see below for details).

If the first segment is a *map key* segment (and explicit *document root* is omitted) the initial dot (`.`) is also not mandatory.

For example, these paths are equal: `$.el`, `.el`, `el`, `['el']`. And they all address the value stored in the "el" key of the top-most map of the document.

An asterisk (`*`) as a key name has a special meaning, and treated as an all-inclusive *keys selection* section (see below). That's it, `$.*` would include all keys of the map in the document root. The `[*]` syntax is invalid, use `[:]` to get the same effect for sequences.

## Path Segment Types

#### Map Key
`.map.key` or `.map['key']`

```python
$.foo[0].second = ['foo'][0]['second']
== 2
```

#### Map Keys Selection
`.map['key1','key2']`

There is a special syntax for the all-inclusive key selection: `.*`. The `[*]` variant is considered as invalid to evade ambiguity with sequences.

```python
$.foo[0]['first','second'] = ['foo'][0]['first','second']
== {"first": "First Bar", "second": 2}

foo[0]['first','second','bar','arr'] = foo[0].*
== {"bar": true, "first": "First Bar", "second": 2, "arr": [1, 2, 3]}
```

#### Sequence Index
`.array[<number>]`

```python
$.foo[0]
== {"bar": True, "first": "First Bar", "second": 2}
```

#### Sequence Slice
`.array[<number (start index)>:<number (stop index, exclusive)>:<number (stride)>]`

Syntax and behaviour are similar to [Python's extended slices](https://docs.python.org/2.3/whatsnew/section-slices.html). 

*Start* is the first inclusive, zero-based element and *stop* is the last *exclusive* element to select. Either or both can be negative, causing the elements to be selected from the end. Either or both can be omitted, effectively marking the first or the last elements (inclusively).

The *stride* can be empty, omitted completely or greater than 0.

If all elements are omitted (`[:]` or `[::]`) the slice is considered to be all-inclusive and equivalent to `[0:MAX_INT:1]`.

```python
$.foo[0].arr[0:3] = foo[0].arr[0:] = foo[0].arr[::1]
== [1, 2, 3]
```

#### Anchor
`&anchor`

Matches elements starting from the given anchor instead of the document root. This segment is only sensible in paths for YAML documents as there is no anchors/aliases concept in the JSON specification.

```python
$.foo[0].bar = &bar
== True
```