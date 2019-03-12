
### Introduction

ACME Software Platform (**Platform**) uses a number of in-house software applications and requires a software system that ensure centralised role-based management of users and their access rights.

Since ACME uses VWMare Horizon as DVI provider than the System shall be based on `Samba AD` and `LDAP`.

#### Platform

The Platform consists of a number of in-house `Servers` and `Clients` applications.

Each `Server` application is designated to provide specific services, there is only one active instance of each `Server`.

Each `Client` application is designated to use services of specific server referred as `Primary Server`, from the user point of view the `Client` allows him to perform functions specific to a `Role Type`.

There may be a number of active instances of `Client`, each instance shall be identified by `Primary Server` as `Role` in order to control services provided to this particular instance.

Each `Client` has also access to data provided by other `Servers` via a set of `Widgets` each designated for presentation of data based on `Role Type`.

**Example**

>  Client application _Weather_ with _Weather Server_ provides Role Type _Weather Operator_, client application _Control_ with _Aircraft Server_ provides Role Type _Aircraft Controller_.

> To distributes processing of data between two operator two instances of _Weather_ application is running - _East Region Weather Operator_ and _West Region Weather Operator_. These Roles are capable to enter, edit and display in various formats meteo data.

> Client application _Control_ has widget _Meteo_ that presents data from _Weather Server_ as simplified map symbols.

`Clients` can be both VMWare Horizon VDI and "fat" clients.

Since VWMare Horizon was selected as DVI provider than User Management System shall be based on `Samba AD`.


#### User Collaboration

To improve collaboration between users `Clients` shall be capable to discover and to display online `Roles` and current `Role` users.

`Clients` also shall provide  VoIP and Instant Messaging (IM) services,  common `Personal` but also `Role` communication, messages and calls may be sent to either `Role` or to `Role Type` as group.

**Example**

> If _Bob_ send a message to _East Region Weather Operator_  this message shall be received by user currently logged in under this `Role`. If _Bob_ send a message to _Weather Operators_ this messages shall be received by all user logged under `Role` of this `Role Type`.

### Users

The Platform operators are performing duty by shifts 24/7/365, therefore one `Role` is assigned to a number of users, but only one of them is logged to the system at given time.

Some operators have `Supervisor` status and they can login to any `Client`, meantime in this case `Primary Server` does not need to identify each instance of `Supervisor` and may consider them to have equal rights.

From time-to-time ACME provides devices with `Clients` for users from the other organisations, these users shall be treated as much as `Supervisor` but with different levels of access rights.

### Scope of Development

The scope of development consists of the following components:
* User Management application (**UMApp**) used by System Administrator (**Admin**) to manage users and their rights;
* LDAP Scheme (**Scheme**) to be added to `Samba AD`
* Library that can be used by `Clients` and `Widgets` to obtain information about `Users`, their `Roles` and permissions.

### Non-functional Requirements

(Скопировать все что у нас было по LDAPEditor)

* Interface based on Qt Controls
* VMWare Style Guide - https://code.vmware.com/web/standards/-/buttons