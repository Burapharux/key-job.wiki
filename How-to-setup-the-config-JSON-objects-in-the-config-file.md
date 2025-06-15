## Config JSON for the NewFormSubmissionStrategy class
### structure
```js
{
    outputTemplate: "your text here: {{placeHolder1}} {{placeHolder2}} your text here",
    fieldMap: {
        placeHolder1: CELL_NAME_1, // Map the value into the {{placeholder}} place in the final output string.
        placeHolder2: CELL_NAME_1
    },
    sheetId: "YOUR_GOOGLE_SHEET_ID",
    sheetName: "YOUR_GOOGLE_SHEET_TAB_NAME",
    formId: "YOUR_GOOGLE_FORM_ID"
}
```
### Explanation
- outputTemplate - The desired output template, which will be used to generate the output to notify. The placeholder must be put in {{}}.
- fieldMap - A JSON object containing the placeholder name as a key, and the cell name (eg, B3, D34) that you want to be mapped into the string.
- sheetId - The ID of your Google Sheet.
- sheetName - The tab name (tab is like a page in Excel).
- formId - The ID of your Google Form.

## Config JSON for the UpdateSheetStrategy class
### Structure
```js
{
    outputTemplate: "your text here: {{placeHolder1}} {{placeHolder2}} your text here",
    fieldMap: {
        placeHolder1: GOOGLE_SHEET_COLUMN_INDEX_1, // Map the value into the {{placeholder}} place in the final output string.
        placeHolder2: GOOGLE_SHEET_COLUMN_INDEX_1
    },
    targetColumn: statusColumnIndex, // The column index that triggers the strategy (1-based)
    sheetId: PropertiesService.getScriptProperties().getProperty('SHEET_ID'), // The ID of the Google Sheet
    sheetName: PropertiesService.getScriptProperties().getProperty('SHEET_NAME') // The name of the Google Sheet
}
```
### Explanation
- outputTemplate - The desired output template, which will be used to generate the output to notify. The placeholder must be put in {{}}.
- fieldMap - A JSON object containing the placeholder name as a key, and the column index (eg, column A is 1, Column B is 2, Column C is 3, and so on) that you want its value to be mapped into the string.
- sheetId - The ID of your Google Sheet.
- sheetName - The tab name (tab is like a page in Excel).
- formId - The ID of your Google Form.
