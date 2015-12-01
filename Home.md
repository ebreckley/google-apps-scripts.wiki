`function onEdit(event) {`
  `var sheet = event.source.getActiveSheet()`
  `var r = sheet.getActiveCell();`
  `var row = r.getRow();`
  `var time = new Date();`
  
  `if (r.getColumn() > 0) {`
      `if (r.getRow() < 25) {`
        `if (sheet.getName()=='Sheet1'){ //checks the sheet`
          `SpreadsheetApp.getActiveSheet().getRange('D' + row.toString()).setValue(new Date());`
        `};`
       `};`
   `};`
`};`