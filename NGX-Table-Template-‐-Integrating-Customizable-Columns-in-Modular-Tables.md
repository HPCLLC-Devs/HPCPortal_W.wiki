# Column Editing Documentation by @FarisRizvanovic

## Contents:
1. [Open Dialog Directive]([Link](https://github.com/HPCLLC-Devs/HPCPortal_W/wiki/NGX-Table-Template-%E2%80%90-Integrating-Customizable-Columns-in-Modular-Tables))
2. [Column Visibility Directive]([Link](https://github.com/HPCLLC-Devs/HPCPortal_W/wiki/NGX-Table-Template-%E2%80%90-Integrating-Customizable-Columns-in-Modular-Tables))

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

#### 4. Visibility Modifier: 
- When controlling the visibility of elements based on user roles, it's important to use [ngClass]="{ hidden: !isAdmin }" instead of *ngIf. The reason for this is that using *ngIf prevents the directive's OnInit lifecycle hook from executing. As a result, the default columns for non-admin users, which are set during OnInit, will not be loaded since all columns are selected by default in this lifecycle hook.

```
<div [ngClass]="{ hidden: !isAdmin }" class="flex items-center justify-center">
    <svg-icon
        tuiHint="Edit columns"
        appOpenColumnEditDialog
        [appOpenColumnEditDialogColumns]="columns"
        [appOpenColumnEditDialogTableName]="tableName"
        (onChange)="randomColumnNumber = $event"
        [svgClass]="'h-5 w-5 cursor-pointer'"
        src="assets/icons/outline/settings.svg">
    </svg-icon>
</div>

```

```
columns = [
    'Category',
    'Barcode',
    'Employee',
    'Badge',
    'Scan Date',
    'Scan Time',
    'Coordinator',
    'Site',
    'Status',
    'Actions',
];

tableName = 'externalScannerTableColumns';
randomColumnNumber = 0;

```

### Implementation Details

- The directive checks if the column settings are available in local storage (this might be later changed to be saved in our database). If not, it saves the current column settings.

- When the host element is clicked, a dialog is opened where users can select which columns to display. After closing the dialog, a change event is emitted to update the view.

## 2. Column Visibility Directive

The Column Visibility Directive controls the visibility of table columns based on the user's preferences stored in local storage.

### Usage

#### 1. Input Properties:
- `@Input() appColumnVisibility`: An object with the following properties:
  - `columnName`: The name of the column (e.g., 'Category').
  - `tableName`: The name of the table, used to retrieve visibility settings from local storage.
  - `randomNumber`: A random number to trigger change detection when the settings are updated.

#### 2. Directive Logic:
- The directive checks if the specified column name is included in the saved column settings for the given table.
- If the column is visible (exists in the stored settings), the directive renders its associated content; otherwise, the content is not rendered.

### Example
```
<ngx-datatable-column
  *appColumnVisibility="{
    columnName: 'Barcode',
    tableName: tableName,
    randomNumber: randomColumnNumber
  }"
  name="Barcode"
  [minWidth]="100"
  prop="value">
  <ng-template let-value="value" ngx-datatable-cell-template>
    <div
      class="custom-label flex min-h-[21px] w-full dark:text-white lg:text-left"
      data-label="Barcode">
      {{ value }}
    </div>
  </ng-template>
</ngx-datatable-column>
```

### Note on randomNumber

The `randomNumber` input in the `appColumnVisibility` directive is used to force change detection when the columns are updated. If anyone has suggestions on improving or avoiding this approach, feel free to explore alternatives.

### Conclusion

These directives allow for a flexible and dynamic approach to managing table columns in an Angular application. The `OpenDialogDirective` facilitates user interaction for column selection, while the `ColumnVisibilityDirective` ensures that the table only displays the columns as per the user's preference.



