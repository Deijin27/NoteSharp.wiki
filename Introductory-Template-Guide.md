# Template Guide

## Templates Introduction

Templates are a powerful feature. All notes can be used as templates within another note by using the following syntax.

`<ti "/path/to/template" "/path/to/dataset" />`

To those familiar with html or xml, the syntax may look familiar. Though it doesn't have attribute names, but instead just an argument order.

The first argument is the path to the note to be used as a template. The second is the path to anoter note file used as a dataset. Looking inside this dataset file, you would see something like this:

```
<di "name" "Mia" />
<di "age" "22" />
```

The file is just a list of key, value pairs with the syntax:

`<di "key" "value" />`

When a note is used as a dataset, anything outside of these tags is ignored. To understand the significance of these key-value pairs, we look inside the note file being used as a template. In that file you may see something like this:

```
# Personal Profile

Name: <di "name" />

Age: <di "age" />
```

If the aformentioned dataset and template notes have the absolute paths `/folder/persondata` and `/folder/profiletemplate` respectively, you could include them in a third note file as follows:

```
<ti "/folder/profiletemplate" "/folder/miadata" />
```

When you press the preview button of that file `<ti ... />` is replaced by:

```
# Personal Profile

Name: Mia

Age: 22
```

The contents of the template note has been inserted into the text; but the `<di ... />` have been replaced by the dataset values with matching keys.

Another way to do it useful in more simple cases would be:

`<ti "/folder/profiletemplate" name="Mia" age="22" />`

## Syntax In Detail

### Data Items

In a note, data-items must have one of the following syntaxes to be recognised:

1. `<di "key" />`
2. `<di key />`
3. `<di "key" "value">`
4. `<di "key">value</dv>`
5. `<di key "value" />`
6. `<di key>value</dv>`

When using syntax 2, 5 or 6 the key must not contain whitespace.

Using the syntax in 4 and 6 for values allows you to include quotation marks inside the value.

When a note is used as a dataset, anything outside of the tags is ignored.

When a note is used as a template, if the key of the data-item is not found in any of the datasets (or if a dataset isn't specified) the value is taken; it is effectively a default. In syntax 1 and 2 there is not value specified, in which case the value is just taken to be nothing.

In the note that you click the preview button while within, any data-items are replaced by their values. This can be useful for testing out how your templates look while creating them, or for testing how the values look when creating a dataset. Though, of course, a note file need not be used exclusively as a template or dataset.

### Template Inputs in Notes

In a note file you may also put a template-input. The syntax is:

`<ti "/path/to/template" "/path/to/dataset1" "path/to/dataset2" />`

Each item should be wrapped with quotation marks. The first item is the path to the template, then after that the paths to the dataset files are listed. You may put as many datasets as you like. Keys are looked for in the first; if not found, they are then looked for in the second, and so on.

You can also not include any dataset at all:

`<ti "/path/to/template" />`

In this case, any data-inputs will take default values.

After datasets (if any), you can directly put key values. This is particularly useful for simple templates with only one or two values.

`<ti "/path/to/template" "/path/to/dataset1" mykey="myvalue" "my key with spaces"="myvalue2" />`

`<ti "/path/to/template" mykey="myvalue"/>`

These keys overwrite any in the datasets (subject to change).

## File Paths

File paths are used within template-inputs to point to note files that you have created. 

```
Root Folder > Folder A > Dataset A
                       > Note A
                       > Folder C > Note B
                                  > Dataset B
            > Folder B > Folder D > Note C
```
*(figure 1)*

Figure 1 shows a file system. Notes to be used as datasets are named appropriately for clarity, but they need not be used exclusively for this.

### Absolute Paths

An absolute path starts with a forward slash. They start from the root folder. The absolute path to "Note B" in the file system shown in figure 1 would be:

`/Folder A/Folder C/Note B`

### Relative Paths

There are two types of relative paths. The first one starts with a `~` and always points to a file relative to file you are in when you click the preview button. If you were in Note A, the path to Dataset A would be

`~Dataset A`

While the path to Dataset B would be:

`~Folder C/Dataset B`

In order to go up backwards rather than forwards through the file tree, you can use two full stops instead of a folder name. This means that in Note B, the relative path of Note C would be:

`~../../Folder B/Folder D/Note C`

The other type of relative path simply starts with anything but a `~` or `/`. This type always refers to a file relative to the note that it is written in. To understand the difference to the other type, consider the following file system:

```
Root Folder > Note A
            > Note C
            > Folder A > Note B
                       > Note C

```
*(figure 2)*

Note that there are two notes called Note C. If the contents of Note B are:

```
<ti "Note C" />
```

And Note A has contents

```
<ti "Folder/Note B" />
``` 

Templates inputs inside a file that is being used as a template will be loaded too!

If you went into Note B and clicked the preview button, what you would see is the contents of the Note C in Folder A. And if you went into Note A and click the preview button, you would see the contents of the same Note C in Folder A.

If however, you were to change the contents of Note B to

```
<ti "~Note C" />
```

what you would see from Note B is the Note C in Folder A; but from Note A you would instead see the contents of the Note C in the Root Folder.

### Quick Access

Files and folders added to quick access (see other guide) can be jumped to by using an asterisk. If Folder D was added to quick access, then the path to a Note C contained within Folder D could be:

`*Folder D/Note C`

### Templates in Dataset-Values

When loading a template, the dataset is loaded and any keys are put directly into the file. The file is then checked for templates. This means that any relative paths (not the `~` type) contained within a dataset-value will be viewed as relative to the file that the dataset-value is put into.

So for a template-input:

`<ti "/Folder A/Note A" "/Folder B/Dataset A" />`

If Dataset A contains a data-input

`<di mykey> <ti "Note B" />  </dv>`

And there is a data-input in Note A

`<di mykey />`

Then Note B will be looked for in Folder A.