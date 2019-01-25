## Epic

LDAP Editor is a cross-platform desktop application (primary platform is Linux). Main purpose is LDAP directory management: browse, search, modify, create and delete objects on LDAP server. 

Элементы [протокола LDAP](https://www.digitalocean.com/community/tutorials/understanding-the-ldap-protocol-data-hierarchy-and-entry-components#what-is-a-directory-service)
- Schema
- Structural objectClasses
- Auxiliary objectClasses
- Data Information Tree (DIT)
- DIT Entry
- Attribute

QLdapEditor предназначен для **редактирования**:
* DIT - добавления и удаления DIT Entries
* DIT Entry - изменения его Auxiliary objectClasses и состав Attributes
* Attribute - изменения его value

QLdapEditor не редактирует Schema, Structural objectClasses и Auxiliary objectClasses, он **использует** их создания и верификации изменения объектов.

## User Stories

### Install application

Remains:
* Put application to the group "Utilities"

### Connect to LDAP Server

Connect to LDAP server (simple authentication)

Remains:
* Automatic/manual reconnect is not implemented
* Connection is always established using server LDAP tree root instead of user-set base DN
* SSL/TLS authentication implemented but not tested (postponed)

### Observe DIT

DIT view with icons

### Observe DIT Entry

User can view list of exiting DIT Entry attributes, attributes are be displayed as list of key-value pairs.

Binary attributes are displayed as HEX. 

Tooltips to attributes cells

> А что у нас в этом Tooltip?

### Edit Attributes Value

User select existing DIT entity and edit values of existing attributes. Editing of the following attributes types are supported:
* Binary
* Boolean
* Integer
* Distinguished Name
* Directory String
* IA5 String
* Object Identifier
* Octet String
* Telephone Number

Editing capabilities for the attributes' values are restricted by attribute type and permission. Color mark for editable (black), read-only (dark gray) or changed (red).

Modified attribute value is saved to the server.

Remains:
* Editing the next attribute types: Generalised Time
* Modified data are not saved to the server

### Edit of DIT Entry Attributes

User select existing DIT Entry and able to add attribute using dropdown with names of available attribute according Entry Classes.

User select existing DIT Entry and able to delete attribute, MUST attributes can't be deleted.

**NEW** For each attribute User view objectClass.

**NEW** Quantity of attributes of the same type is restricted by multiplicity defined in the objectClass.

Remains:
* New attribute names are not checked???

### Edit of DIT Entry Axillary ObjectClasses

User select existing DIT Entry and able to add and delete Axillary ObjectClasses.

When Axillary ObjectClass is deleted its attributes are also deleted, both MUST and MAY type.

### Edit DIT

User select existing DIT Entry and able add children Entry by selection of Structural ObjectClass. List of applicable Structural ObjectClasses is defined by the schema.

User select existing DIT Entry and able to delete it, in case this entry has children they are also deleted.

### Complex Search

Search LDAP attributes


### List of LDAP Attributes Type

Типы не обязательные для реализации выделены италиком.

|Numeric OID|Description|
|---|---|
|1.3.6.1.4.1.1466.115.121.1.5|Binary|
|1.3.6.1.4.1.1466.115.121.1.6|_Bit String_|
|1.3.6.1.4.1.1466.115.121.1.7|Boolean|
|1.3.6.1.4.1.1466.115.121.1.8|_Certificate_|
|1.3.6.1.4.1.1466.115.121.1.9|_Certificate List_|
|1.3.6.1.4.1.1466.115.121.1.10|_Certificate Pair_|
|1.3.6.1.4.1.1466.115.121.1.11|_Country String_|
|1.3.6.1.4.1.1466.115.121.1.12|Distinguished Name|
|1.3.6.1.4.1.1466.115.121.1.14|_Delivery Method_|
|1.3.6.1.4.1.1466.115.121.1.15|Directory String|
|1.3.6.1.4.1.1466.115.121.1.21|_Enhanced Guide_|
|1.3.6.1.4.1.1466.115.121.1.22|_Facsimile Telephone Number_|
|1.3.6.1.4.1.1466.115.121.1.23|_Fax_|
|1.3.6.1.4.1.1466.115.121.1.24|Generalized Time|
|1.3.6.1.4.1.1466.115.121.1.25|_Guide_|
|1.3.6.1.4.1.1466.115.121.1.26|IA5 String|
|1.3.6.1.4.1.1466.115.121.1.27|Integer|
|1.3.6.1.4.1.1466.115.121.1.28|_JPEG_|
|1.3.6.1.4.1.1466.115.121.1.33|_MHS OR Address_|
|1.3.6.1.4.1.1466.115.121.1.34|_Name And Optional UID_|
|1.3.6.1.4.1.1466.115.121.1.36|_Numeric String_|
|1.3.6.1.4.1.1466.115.121.1.38|Object Identifier|
|1.3.6.1.4.1.1466.115.121.1.39|_Other Mailbox_|
|1.3.6.1.4.1.1466.115.121.1.40|Octet String|
|1.3.6.1.4.1.1466.115.121.1.41|_Postal Address_|
|1.3.6.1.4.1.1466.115.121.1.42|_Protocol Information_|
|1.3.6.1.4.1.1466.115.121.1.43|_Presentation Address_|
|1.3.6.1.4.1.1466.115.121.1.44|_Printable String_|
|1.3.6.1.4.1.1466.115.121.1.49|_Supported Algorithm_|
|1.3.6.1.4.1.1466.115.121.1.50|Telephone Number|
|1.3.6.1.4.1.1466.115.121.1.51|_Teletex Terminal Identifier_|
|1.3.6.1.4.1.1466.115.121.1.52|_Telex Number_|
|1.3.6.1.4.1.1466.115.121.1.53|_UTC Time_|