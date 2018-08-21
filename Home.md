Welcome to the OthZero wiki!

# Contents

* [Concepts](#concepts)
* [ToDos](#todos)

***

## Concepts

1. [General](#general)
2. [Account](#account)
3. [Role](#role)
3. [Permission](#permission)
4. [Resource](#resource)

***

### General

at the OthZero ecosystem, any **User** and **App** Consider as an _Account_, that its starting point of the Authentication lifecycle that works with [JSON Web Token](https://jwt.io/) and basic authentication.
The OthZero is a role-based access control system concretely any _Account_ can have many _Role_ and roles have many _Permission_ that defined for _Resource_.

### Account

_Account_ has the following fields.

**required** `string _id`: unique identity over the entire _Account_ document its UUID.  
**required** `string org`: any entity can have multiple accounts with a distinct organization.  
**required** `enum type`: it's an enum of _user_ or _app_.  
**required** `string name`:
**required** `string credential`:
**required** `string verification`:
**required** `string username`:
**required** `string password`:
**required** `string email`:
**required** `string accessToken`:
     
**required** `string createdDate`:
**required** `string editedDate`:
**required** `string expiredDate`:
