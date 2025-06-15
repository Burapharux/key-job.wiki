## Config JSON for the NewFormSubmissionStrategy class
### structure
```js
{
    outputTemplate: "your text here: {{placeHolder1}} {{placeHolder2}} your text here",
    fieldMap: {
        placeHolder1: CELL_NAME_1, // Map the value into the {{placeholder}} place in the final output string.
        placeHolder2: CELL_NAME_2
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
        placeHolder2: GOOGLE_SHEET_COLUMN_INDEX_2
    },
    targetColumn: "GOOGLE_SHEET_COLUMN_INDEX_3", // The column index that triggers the strategy (1-based)
    sheetId: "YOUR_GOOGLE_SHEET_ID",
    sheetName: "YOUR_GOOGLE_SHEET_TAB_NAME"
}
```
### Explanation
- outputTemplate - The desired output template, which will be used to generate the output to notify. The placeholder must be put in {{}}.
- fieldMap - A JSON object containing the placeholder name as a key, and the column index (eg, column A is 1, Column B is 2, Column C is 3, and so on) that you want its value to be mapped into the string.
- targetColumn - The column index of the column that you want to be notified when it changes. The numbering is the same as that in the fieldMap.
- sheetId - The ID of your Google Sheet.
- sheetName - The tab name (tab is like a page in Excel).
