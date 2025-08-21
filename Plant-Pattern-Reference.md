The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [RFC 2119](https://tools.ietf.org/html/rfc2119).

---
# Introduction

As with all JSON files, all contents in a file are contained within a single top-level object, referred to as the `Root`. The `Root` consists of two main parts:
1. `metadata` — Meta-information (describing the Pattern author, version, provided content, etc.)
2. One or more `Provide` objects, whose keys **must** appear in the `provides` field of `metadata`; otherwise, the program will not scan them. Each `Provide` object is interpreted as a "page." When loading a JSON, each "page" provided will be loaded into the configuration, but they can be individually removed. Additionally, when saving settings, unused "pages" will be automatically removed.

# `metadata` Object

<table>
  <tr>
    <th>Field Name</th>
    <th>Requirement</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td rowspan="2"><code>provides</code></td>
    <td rowspan="2"><strong>Required</strong></td>
    <td><code>object</code></td>
    <td>Defines one or more <code>Provide</code> objects with keys as their names. Each <code>Provide</code> name **must** appear in the <code>Root</code>.</td>
  </tr>
  <tr>
    <td><code>string[]</code></td>
    <td>Defines one or more string names interpreted as <code>Provide</code> objects containing only ID information.</td>
  </tr>
  <tr>
    <td><code>author</code></td>
    <td ><strong>Required</strong></td>
    <td><code>string</code></td>
    <td>Identifies the author's name.</td>
  </tr>
  <tr>
    <td><code>encoder_v</code></td>
    <td ><strong>Required</strong></td>
    <td><code>enum&lt;string&gt;; &lt;string&gt;;</code></td>
    <td>Specifies the decoder version applicable. This value only updates when a breaking change occurs in the decoder. Currently available value: <code>beta-1.0</code>.</td>
  </tr>
</table>

## `ProvideData` Object

The `ProvideData` object provides information required for each `Provide`. It does not affect any vegetation generation rules. Its contents are displayed in the GUI header.

<table>
  <tr>
    <th>Field Name</th>
    <th>Requirement</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>mc_ver</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>string</code></td>
    <td>Indicates the required Minecraft version.</td>
  </tr>
  <tr>
    <td><code>state</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>Macro</code></td>
    <td>A string that accepts macro expansion. Used to provide warning information (e.g., warning that this page provides illegal vegetation). If provided, the GUI displays a warning icon in the header.</td>
  </tr>
  <tr>
    <td><code>mods</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>string[]</code></td>
    <td>An array of mod names. If provided, the GUI shows which mods are required for this page in the header.</td>
  </tr>
</table>

---
# `Provide` Object

Declares a new "page." The key name of this object **must** appear in `metadata.provides`. Within a `Provide`, one or more "groups" can be declared, where each key is a group name and the value is a set of vegetation `Pattern` key-value pairs. All vegetation will be grouped in the GUI. All `Pattern` objects within the same `Provide` **must not** have duplicate names. Its structure looks like:
```json
  "provide_name": {  
    "group1":{  
      "plant1": {PatternObject...},
      "plant2": {PatternObject...},
      "plant3": {PatternObject...},
      ......
    },
    "group2":{  
      "plant4": {PatternObject...},
      .......
    },
    ......
  }  
```
---
# `Pattern` Object

The `Pattern` object defines a vegetation generation pattern. Besides the full definition method, it also supports two simplified structural syntaxes.

<table>
  <tr>
    <th>Field Name</th>
    <th>Requirement</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>habit</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>enum&lt;string&gt;</code></td>
    <td>Indicates the growth environment of the plant. Currently, there are three options: <code>terrestrial</code> (default), <code>submerged</code>, <code>floating</code>. (Note: To implement hanging plants similar to vanilla <code>cave_vines</code>, use <code>terrestrial</code>, but this will allow it to generate on the ground as well; do not place it on the ground.)</td>
  </tr>
  <tr>
    <td><code>foundations</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>string[]</code></td>
    <td>An array of material IDs, where the first value becomes the preferred foundation. If not provided, the <code>Pattern</code> accepts all foundation types.</td>
  </tr>
  <tr>
    <td><code>state</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>enum&lt;string&gt;[]</code></td>
    <td>Does not affect the generation pattern. Indicates that the <code>Pattern</code> is in certain state(s) and displays warning information. Currently, only one optional value exists: <code>illegal</code> (indicates that the <code>Pattern</code> generates illegal structures and block updates must be disabled before entering the game).</td>
  </tr>
  <tr>
    <td><code>settings</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>Settings</code></td>
    <td>Declares globally referenced variables.</td>
  </tr>
  <tr>
    <td><code>data</code></td>
    <td ><strong>Required</strong></td>
    <td><code>Element[]</code></td>
    <td>Declares a series of <code>Pattern</code> components (blocks), with indices increasing along the plant growth direction.</td>
  </tr>
</table>

## `Settings` Object

The `Settings` object allows setting global variables for the `Pattern` (e.g., ensuring all component blocks face the same direction) or providing UI variables for user control. Its two subfields, `global_properties` and `ui_properties`, are both optional. They are objects, where each field is declared as a variable name. To reference the variable in context, simply prepend `#` to the variable name:

```json
"settings": {  
  "ui_properties": {  
    "var1_name": {......}
  }, 
  "global_properties": {  
    "var2_name": ......
  }  
}
```
Variables declared in `ui_properties` are interpreted according to the way specified by their `type` field. Variables declared in `global_properties` have the type `Property`.

### UI Variable Types

Currently, two forms of UI variables are provided:
#### Range
Specifies an integer range. The generator will randomly select a value within this range. Declaration format:
```json
"ui_var_name": {  
  "desc": "optional description",  
  "type": "range",  
  "max": 10,  
  "min": 1,  
  "default": "2~3"  //Two integers connected by "~"
}
```
#### Percentage
Specifies a probability. The generator will produce 1 according to this probability, otherwise 0. Declaration format:
```json
"ui_var_name": {  
  "desc": "optional description",  
  "type": "percent",  
  "default": "50%"  //An integer followed by "%"
}
```
 
## `Element` Object

The `Element` object specifies a single generation unit of a `Pattern`:

<table>
  <tr>
    <th>Field Name</th>
    <th>Requirement</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>block</code></td>
    <td ><strong>Required</strong></td>
    <td><code>string</code></td>
    <td>The block ID written in the format <code>domain:name</code>. No properties can be added.</td>
  </tr>
  <tr>
    <td><code>properties</code></td>
    <td ><strong>Optional</strong></td>
    <td><code>object</code></td>
    <td>Keys are block property names, and values can be <code>Property</code> or variables declared in <code>global_properties</code>.</td>
  </tr>
  <tr>
    <td rowspan="2"><code>times</code></td>
    <td  rowspan="2"><strong>Optional</strong></td>
    <td><code>int</code></td>
    <td>Specifies how many times this unit is generated consecutively. Default is 1.</td>
  </tr>
  <tr>
    <td><code>Variant&lt;int&gt;</code></td>
    <td>Can reference a variable declared in <code>ui_properties</code> (controlled by the user).</td>
  </tr>
</table>

## `Property`

To allow a single `Pattern` to generate multiple different instances, we introduce `Property`. A `Property` represents the optional values of a block property. A `Property` can be a `string` or `string[]`. When a `Property` is a `string[]`, it means the block property has multiple possible values, and the generator will randomly select one as the actual property value of the block. For example:
```json
{
"block":"minecraft:pink_petals",  
"properties": {  
  "flower_amount": [1,2,3,4],  
  "facing": ["north","south","east","west"]  
}
```
This `Element` can generate 16 different combinations of property values for `pink_petals`.

When properties need to be shared across multiple `Element`s, `global_properties` should be used. For example, to make all blocks of a plant face the same direction:
```json
"burnweed": {  
  "settings": {  
    "global_properties": {  
      "a_facing": ["north","south","east","west"],  
      "a_size": [0,1,2]  
    }  
  },  
  "data": [  
    {  
      "block": "verdantvibes:burnweed",  
      "properties": {  
        "facing": "#a_facing",  
        "size": "#a_size",  
        "half": "lower"  
      }  
    },  
    {  
      "block": "verdantvibes:burnweed",  
      "properties": {  
        "facing": "#a_facing",  
        "size": "#a_size",  
        "half":"upper"  
      }  
    }  
  ]
```