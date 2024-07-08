# DEVELOPMENT STANDARDS
Standard to be implemented during development, to ensure feature and design consistency. The [Readme.md](https://github.com/HPCLLC-Devs/HPCPortal/blob/main/README.md) file can be used as reference pointing to this issue .

## Case (camel, pascal, kebab)
The standard conventions for naming variables, functions, and other identifiers.
* Angular - Front-end Development: Use camelCase (Used for class names, properties, and methods).
* Angular - Naming files and folders: kebab-case.
* C# ASP.NET - Back-end Development: Use PascalCase.

## SEARCH AND INPUT BOXES 
- Uniform search functionality. https://github.com/HPCLLC-Devs/HPCPortal/issues/401
     - Textboxes: trimming leading whitespaces (such as ' test' to 'test')
     - Textboxes and Dropdowns: enable live search results, eliminating the need for an 'Apply' button.
     -   **Dropdown common controller: https://github.com/HPCLLC-Devs/HPCPortal/issues/808**
       - Dropdowns: automatically filters records, excluding empty records
       - Dropdown for Time: auto select the closest time range. E.g. if 1:00 PM show options for 12:30 PM and 1:30 PM. Preventing the user from having to scroll make small time adjustments.
       - Dropdown: remember settings, such as the last selected camera
- Uniform Pagination https://github.com/HPCLLC-Devs/HPCPortal/issues/384
     - Dropdown with options ranging from 10, 20, 50, 100
     
- Standard Date and Time https://github.com/HPCLLC-Devs/HPCPortal/issues/375
    - Date-Picker: filters dates, excluding dates without records.
    - For Users: users should always have a consistent date and time expressed in MM/DD/YYYY hh:mm AM/PM
    - For Dev Logs: use a more readable and sortable formatting using YYYY/MM/DD hh:mm:ss (ISO 8601 Standard)
    - UTC Conversion only for Timestamps (global method: https://github.com/HPCLLC-Devs/HPCPortal/issues/805)
     
![image](https://github.com/HPCLLC-Devs/HPCPortal/assets/134107822/385ff5c3-bb3f-4f03-be81-23530754da26)

CALENDARS: 
- CALENDAR WEEK: SUN to SAT https://github.com/HPCLLC-Devs/HPCPortal/issues/672
     - Sunday is the beginning of the week (this should be standard across all date pickers)
- Clear button https://github.com/HPCLLC-Devs/HPCPortal/issues/736

## API RESTful NAMING CONVENTION
- API Naming Conventions: Adopt a hybrid approach for API naming. Use RESTful conventions for new developments and document current APIs not following these standards for gradual integration.

![image](https://github.com/HPCLLC-Devs/HPCPortal/assets/134107822/ff4534c8-8d8d-4027-af51-f94ec2eb4409)
