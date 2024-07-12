# RBAC Specification

## RBAC: Role-Based Access Control (Front End changes)
- We have added the RBAC module into the Settings page under Sidebar Menu Access Control. This can only be accessed by the Admin and Manager.
![RBAC Specification_v1_Page_1_Image_0001](https://github.com/user-attachments/assets/8cf5294d-64e9-49ac-bca5-d9489b571599)

- All the menus which we have added into `\src\app\core\constants\menu.ts` will be added to the above Access Control.
![RBAC Specification_v1_Page_1_Image_0002](https://github.com/user-attachments/assets/055f1121-d1dd-4b5a-baae-7b540bcda2d7)

- As of now, we have added the roles property to each menu which is only for reference purposes.
- Whenever we add any new menu, the `isShow` property should be `true` by default.
- Though we have not set any Role Permission to any of the menus in RBAC, Admin and Manager will have default access to each menu.
- We have also added the module-wise permission for the Parent Menus for reference purposes which will also be dynamically set using the RBAC module using `AuthGuard`.
![RBAC Specification_v1_Page_2_Image_0001](https://github.com/user-attachments/assets/7d946b60-5a3a-4944-995a-f11924285087)

![RBAC Specification_v1_Page_2_Image_0002](https://github.com/user-attachments/assets/aabd4345-7df2-4702-80cb-f59900b459c1)

## RBAC: Role-Based Access Control (Back End changes)
- In API, we have added the Permission attribute to check which API will have permission. Previously we were giving permission based on the Roles, now after RBAC implementation, we are giving permission to API based on the RBAC Pages permission set.
- For that, we have added Constant Menu (Same As `menu.ts` in Front End Side) into API as below.
![RBAC Specification_v1_Page_3_Image_0001](https://github.com/user-attachments/assets/d0769975-f373-40af-a52c-e2a7b211f2be)

- When we create the API and if we want those APIs to be exposed to the particular page's Permission only, then we have to add the Permission Attribute with the particular Menu.
- e.g., If we want the API to be exposed to only the QRBarcode Scanner page, then we have to add the Permission attribute as below.
![RBAC Specification_v1_Page_3_Image_0002](https://github.com/user-attachments/assets/09dca388-235d-4a0b-9709-ca4dc45e8fb6)

- If you want any API to be called globally or without any permission, then we do not have to write the Permission attribute, or you can set it as Global.
