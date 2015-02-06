When user is not logged in to the system user is assigned a special guest user which has role Anonymous User with SID = "a86976fe-e20c-4c30-ac27-0c9b2691bb8a". 

If you create a role with this SID and assign permission guest user will be able to access those objects.

This is useful for read only access to resources (objects, images etc.) and some insert only permission for example to cosmos.users object for user signup.

Similarly all signed in user is assigned a special role with SID = "08c6393a-72d8-4b0e-a6f4-8af45ccdd4b1". You may grant some access to all signed in user by creating a role using this SID. All users also has the anonymous role by default.

The SID values are defined in `cosmos.rbac.object` as follows:


`ANONYMOUS_USER_ROLE_SID = 'a86976fe-e20c-4c30-ac27-0c9b2691bb8a'`

`LOGGED_IN_USER_ROLE_SID = '08c6393a-72d8-4b0e-a6f4-8af45ccdd4b1'`
