<p align="center">
This page serves as the full documentation of each component for the <strong>Drawio-Text-Extractor</strong> program. Contact the developer to report any issues.<br>
Written by Michael Warmbier

</p>

<hr><br>

## Libaries

`fs`: used to access, read and write to files utilized.<br>
`{ promisify }` from `util`: used to convert the read/write functions used with `fs` to async functions.<br>
`xml-js`: used to convert XML files to JSON.<br>
`node-xlsx`: used to convert 2D list data into build-able `.xlsx` binary data.<br>

<br>

## Data Elements

&#9;Each variable described here is _global_ within the only file containing code, `app.js`.

`let returnType`: stores the current file type to be returned by the program (intended data: `Object.type`). [`type`]<br>
`let fileName`: stores each file name being used by the program. [`string[]`]<br>
`let exFolders`: stores the name of each file to be excluded from `-deepscan`. [`string[]`]<br>
`let totalfiltered`: used to record the total number of values filtered by the RegEx argument. [`Int`]<br>
`let filteredArgument`: stores the RegEx argument to be used to filter results. [`RegEx`]<br>
`const tempLabel = '[FILE LABEL]: `: Used for separating the results by file. <br>
`const args = process.argv`: stores the arguments provided by the terminal input. <br>
`const type = { .. }`: used in place of TypeScript's `enum` to store the file type being returned by the program. <br>
`const clr = { .. }`: used to store ANSI codes for terminal colors. <br>
`const readFileAsync = promisify(fs.readFile)`: stores `async` vraiant of `fs.readFile`. <br>
`const writeFileAsync = promisify(fs.writeFile)`: stores `async` vraiant of `fs.writeFile`. <br>

<br>

## Functions

&#9;Each function in this application is defined globally within the only one file containing code, `app.js`.

### `main()`

The flow of logic for the application is as follows:

1. Load the arguments from the user input, including the scope/type arguments and the files that result from them.
2. Iterate through each provided file, whether the total is one or many
3. **Within**: open the indexed file and store its content.
4. **Within**: parse the internal content from XML into JSON using `xml-js`, and then a JavaScript object.
5. **Within**: parse the JavaScript object to find all values under a `value` key.
6. **Within**: pass these 'dirty values' into a function that cleans them of all HTML/XML elements.
7. Afterwards, convert the resulting list into the return type indicated by the user.

**Description**: The main function called on entry<br>
**Arguments**: N/A<br>
**Returns**: `Void`<br>
**Handled Errors**: None<br>
**Async**: Yes<br>

### `printErr(str)`

**Description**: Prints an error string and then terminates the application<br>
**Arguments**: `str`:`string`(any)<br>
**Returns**: `Never`<br>
**Handled Errors**: None<br>
**Async**: No<br>

### `openFile(dir)`

**Description**: Opens given file and returns it as a string<br>
**Arguments**: `dir`:`string`(any)<br>
**Returns**: `string`<br>
**Handled Errors**: [01](##Errors)<br>
**Async**: Yes<br>

### `loadArguments()`

**Description**: Loads arguments into associated global variables, including the list of files to interact with<br>
**Arguments**: N/A<br>
**Returns**: `Void`<br>
**Handled Errors**: [05](##Errors)<br>
**Async**: No<br>

### `scanDir(folder, deep=false, first=true)`

**Description**: Scans (either locally or globally) within the provided directory and returns the list of all file names containing `.drawio`<br>
**Arguments**: `folder`:`string`(any), `deep=false`:`bool`, `first=true``bool`<br>
**Returns**: `string[]`<br>
**Handled Errors**: [03](##Errors)<br>
**Async**: No<br>

### `findKey(obj, target)`

**Description**: Parses JavaScript `Object` and returns a list of all values that match the `target` key<br>
**Arguments**: `obj`:`Object`(any), `target`:`string`(any)<br>
**Returns**: `string[]`<br>
**Handled Errors**: None<br>
**Async**: No<br>

### `cleanText(textList, i)`

**Description**: Removes all HTML/XML elements from the `string` items within the provided list<br>
**Arguments**: `textList:`string[]`(any), `i`:`int`(any)<br>
**Returns**: `string[]`<br>
**Handled Errors**: None<br>
**Async**: No<br>

### `formatExcelArray(arr)`

**Description**: Formats array for use in exporting to an Excel file and CLI output<br>
**Arguments**: `arr`:`string(any)<br>
**Returns**: `string[]`<br>
**Handled Errors**: None<br>
**Async**: No<br>

### `convertToReturnType(allText)`

**Description**: Converts text elements to appropriate result and writes to relevant file type<br>
**Arguments**: `allText`:`string[]`(any)<br>
**Returns**: `Void`<br>
**Handled Errors**: [04](##Errors)<br>
**Async**: Yes<br>

<br>

## Errors

### `01: Unable to open file`
**Description**: `openFile()` encountered error while waiting for `readFileAsync()` return promise<br>
**Fatal**: Yes<br>
### `02: Please enter a file`
**Description**: The second index provided by `process.argv` was `null`<br>
**Fatal**: Yes<br>
### `03: Folder does not exist`
**Description**: The location provided was considered invalid by `fs.readdirSync` (`fs` library)<br>
**Fatal**: Yes<br>
### `04: Unable to save Result.<type>`
**Description**: Error encountered during the `convertToReturnType()` function.<br>
**Fatal**: Yes<br>
### `05: Invalid RegEx.<type>`
**Description**: RegEx string was deemed invalid to a fatal degree.<br>
**Fatal**: Yes<br>