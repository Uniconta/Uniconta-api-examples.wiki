This page will explain the static class, `UnicontaAPIManager`.

### Initializing 
The first thing to do, when using the `UnicontaAPIManager`, is to change the _key Guid in the `Initialize` method.

In order to use the `UnicontaAPIManager`, the `Initialize` method must be called first. Typically this is done in the initialize method of a WPF control, or a similar situation.

### Managing companies
The `UnicontaAPIManager` allows the developer to handle which company to be picked. See the "Company methods" region in the code.

### Login & Logout
The `Login` method takes a username and password, and returns the ErrorCodes of the login result. This way you can handle login exceptions how you want.

A good habit is to call the `Logout` method on `onClose` events of forms. Otherwise you leave your connection dangling for multiple days. Try to minimize connections to the API. 

### CRUD API
After initializing the `UnicontaAPIManager`, you can always call the `GetCrudAPI` method to get a CRUD API, simple as that.

