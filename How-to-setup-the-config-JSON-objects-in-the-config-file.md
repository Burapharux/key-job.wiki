## Config JSON for the UpdateSheetStrategy class
### structure
```js
{
    outputTemplate: "your text here: {{placeHolder1}} {{placeHolder2}} your text here",
    fieldMap: {
        placeHolder1: CELL_NAME_1,        // Maps 'title' placeholder to the form field 'Summary'
        placeHolder2: CELL_NAME_1// Maps 'department' placeholder to the form field 'Department'
    },
    sheetId: A, // The ID of the Google Sheet
    sheetName: B, // The name of the Google Sheet
    formId: C // The ID of the Google Form
}
```