# Interface: Props<Name\>

[MaskedField](../wiki/MaskedField).Props

Base field props interface

## Type parameters

| Name | Type |
| :------ | :------ |
| `Name` | extends `string` |

## Hierarchy

- [`FieldProps`](../wiki/FieldProps)<`Name`\>

  ↳ **`Props`**

## Table of contents

### Properties

- [mask](../wiki/MaskedField.Props#mask)
- [source](../wiki/MaskedField.Props#source)
- [name](../wiki/MaskedField.Props#name)
- [inputComponent](../wiki/MaskedField.Props#inputcomponent)
- [onChange](../wiki/MaskedField.Props#onchange)
- [stub](../wiki/MaskedField.Props#stub)
- [value](../wiki/MaskedField.Props#value)
- [label](../wiki/MaskedField.Props#label)

## Properties

### mask

• **mask**: `string`

___

### source

• **source**: `string`

___

### name

• **name**: `Name`

#### Inherited from

[FieldProps](../wiki/FieldProps).[name](../wiki/FieldProps#name)

___

### inputComponent

• `Optional` **inputComponent**: `ForwardRefExoticComponent`<[`InputProps`](../wiki/MaskedField.InputProps) & `RefAttributes`<`HTMLInputElement`\>\>

___

### onChange

• `Optional` **onChange**: [`FieldChangeEvent`](../wiki/FieldChangeEvent)<`Name`, `string`\>

___

### stub

• `Optional` **stub**: `string`

___

### value

• `Optional` **value**: `string`

___

### label

• `Optional` **label**: `string`

#### Inherited from

[FieldProps](../wiki/FieldProps).[label](../wiki/FieldProps#label)
