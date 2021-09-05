## 1. For Adding members: 

If you are trying to add group of users in dynamic role for row level security, this could be performed by adding security group and creating security group in O365 admin center. In this scenario, you can create security groups on O365 admin center: [Create, edit, or delete a security group in the Office 365 admin center](https://docs.microsoft.com/en-us/microsoft-365/admin/email/create-edit-or-delete-a-security-group?redirectSourcePath=%252fen-us%252farticle%252fCreate-edit-or-delete-a-security-group-in-the-Office-365-admin-center-55c96b32-e086-4c9e-948b-a018b44510cb&view=o365-worldwide). Then add all users into corresponding security group. You can use the following groups to set up row level security.

•	Distribution Group

•	Mail-enabled Group

•	Security Group

Note, however, that Office 365 groups are not supported and cannot be added to any roles.

Then on Power BI Service, you can add security group as member of a role. [Row-level security (RLS) with Power BI](https://docs.microsoft.com/en-us/power-bi/admin/service-admin-rls)
[Can you use GROUPS with Power BI Row-Level Security (RLS)???](https://www.youtube.com/watch?v=oxYQ2GGefrs)

## 2. You can take advantage of the DAX USERPRINCIPALNAME function which will returns the user name of currently logged user. 

This DAX function is use in RLS for authorization, using this user only can see their own data. In Power BI desktop, it returns name of PC(domain\user) and in Power BI service returns the login email of currently logged user.

[USERPRINCIPALNAME – DAX Guide](https://dax.guide/userprincipalname/)

[DAX USERPRINCIPALNAME - Use in RLS - Power BI Docs](https://powerbidocs.com/2021/01/18/dax-userprincipalname-use-in-rls/)

For more details on dynamic row level security in Power BI: [Setting Up Power BI Row Level Security](https://www.youtube.com/watch?v=Sv0bZ6jDmI4)

### Dynamic row level security

-captures the user logged into power bi report and check permissions against a table in the data model

-matches the user's login to acceptable rows based on relationships in the data model

[![](https://powerbidocs.com/wp-content/uploads/2021/01/DAX-UPN.png)]
 

