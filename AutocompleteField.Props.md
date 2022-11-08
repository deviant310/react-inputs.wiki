# Interface: Props<Name, Option\>

[AutocompleteField](../wiki/AutocompleteField).Props

Autocomplete field props interface

## Type parameters

| Name | Type |
| :------ | :------ |
| `Name` | extends `string` |
| `Option` | `Option` |

## Hierarchy

- [`FieldProps`](../wiki/FieldProps)<`Name`\>

  ↳ **`Props`**

## Table of contents

### Methods

- [displayValueForOption](../wiki/AutocompleteField.Props#displayvalueforoption)
- [getOptionKey](../wiki/AutocompleteField.Props#getoptionkey)
- [optionsBuilder](../wiki/AutocompleteField.Props#optionsbuilder)

### Properties

- [optionComponent](../wiki/AutocompleteField.Props#optioncomponent)
- [name](../wiki/AutocompleteField.Props#name)
- [containerComponent](../wiki/AutocompleteField.Props#containercomponent)
- [dropdownComponent](../wiki/AutocompleteField.Props#dropdowncomponent)
- [inputComponent](../wiki/AutocompleteField.Props#inputcomponent)
- [onChange](../wiki/AutocompleteField.Props#onchange)
- [selected](../wiki/AutocompleteField.Props#selected)
- [label](../wiki/AutocompleteField.Props#label)

## Methods

### displayValueForOption

▸ **displayValueForOption**(`option`): `string`

A function that should return the string to display in the input when the option is selected.

#### Parameters

| Name | Type |
| :------ | :------ |
| `option` | `Option` |

#### Returns

`string`

___

### getOptionKey

▸ **getOptionKey**(`option`): `string` \| `number`

A function that should return the unique key to identify every option component in React DOM tree.

#### Parameters

| Name | Type |
| :------ | :------ |
| `option` | `Option` |

#### Returns

`string` \| `number`

___

### optionsBuilder

▸ **optionsBuilder**(`editingValue`): `Option`[]

A function that should return the current selectable options array given the current editing value.

#### Parameters

| Name | Type |
| :------ | :------ |
| `editingValue` | `string` |

#### Returns

`Option`[]

## Properties

### optionComponent

• **optionComponent**: `FunctionComponent`<[`OptionProps`](../wiki/AutocompleteField.OptionProps)<`Option`\>\>

Option component from which options list are rendering

___

### name

• **name**: `Name`

#### Inherited from

[FieldProps](../wiki/FieldProps).[name](../wiki/FieldProps#name)

___

### containerComponent

• `Optional` **containerComponent**: `FunctionComponent`<[`ContainerProps`](../wiki/AutocompleteField#containerprops)\>

Custom container component

___

### dropdownComponent

• `Optional` **dropdownComponent**: `FunctionComponent`<[`DropdownProps`](../wiki/AutocompleteField#dropdownprops)\>

___

### inputComponent

• `Optional` **inputComponent**: `FunctionComponent`<[`InputProps`](../wiki/AutocompleteField.InputProps)\>

Custom input component

___

### onChange

• `Optional` **onChange**: [`FieldChangeEvent`](../wiki/FieldChangeEvent)<`Name`, ``null`` \| `Option`\>

Field change event handler

___

### selected

• `Optional` **selected**: ``null`` \| `Option`

Current selected option

___

### label

• `Optional` **label**: `string`

#### Inherited from

[FieldProps](../wiki/FieldProps).[label](../wiki/FieldProps#label)
