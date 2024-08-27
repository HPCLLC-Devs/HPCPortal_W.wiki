# Column Editing Documentation

## Contents:
1. [Open Dialog Directive](#open-dialog-directive)
2. [Column Visibility Directive](#column-visibility-directive)

This documentation explains how to use the Open Dialog Directive and Column Visibility Directive in your Angular application. These directives are designed to work together, enabling column visibility management and column editing in an ngx-datatable.

## 1. Open Dialog Directive

The Open Dialog Directive handles the opening of a dialog where users can edit the visibility of table columns. It uses the Taiga UI `TuiDialogService` to display a dialog component.

### Usage

#### 1. Input Properties:
- `@Input() appOpenColumnEditDialogColumns`: An array of column names that the table should display. Example: `['Category', 'Barcode', 'Employee']`.
- `@Input() appOpenColumnEditDialogTableName`: The name of the table, which is used as a key to store and retrieve column visibility preferences from local storage.

#### 2. Output Properties:
- `@Output() onChange`: Emits a random number to trigger change detection in other parts of the application (e.g., when column visibility has been updated).

#### 3. Host Listener:
- The directive listens for click events on the host element, which opens the column edit dialog.
