# Interface: Props<Name\>

[NumberField](../wiki/NumberField).Props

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

- [name](../wiki/NumberField.Props#name)
- [inputComponent](../wiki/NumberField.Props#inputcomponent)
- [max](../wiki/NumberField.Props#max)
- [min](../wiki/NumberField.Props#min)
- [onChange](../wiki/NumberField.Props#onchange)
- [value](../wiki/NumberField.Props#value)
- [label](../wiki/NumberField.Props#label)

## Properties

### name

• **name**: `Name`

#### Inherited from

[FieldProps](../wiki/FieldProps).[name](../wiki/FieldProps#name)

___

### inputComponent

• `Optional` **inputComponent**: `FunctionComponent`<[`InputProps`](../wiki/NumberField#inputprops)\>

___

### max

• `Optional` **max**: `number`

___

### min

• `Optional` **min**: `number`

___

### onChange

• `Optional` **onChange**: [`FieldChangeEvent`](../wiki/FieldChangeEvent)<`Name`, `number`\>

___

### value

• `Optional` **value**: `number`

___

### label

• `Optional` **label**: `string`

#### Inherited from

[FieldProps](../wiki/FieldProps).[label](../wiki/FieldProps#label)
