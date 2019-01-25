## Epic

Элементы [протокола LDAP](https://www.digitalocean.com/community/tutorials/understanding-the-ldap-protocol-data-hierarchy-and-entry-components#what-is-a-directory-service)
- Schema
- Structural objectClasses
- Auxiliary objectClasses
- DIT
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


### Connect to LDAP server

Remains:
* SSL/TLS connection types are implemented but not tested

### Observe LDAP tree

LDAP Tree view with icons

### Observe attributes

Attributes list according actual schema data
Tooltips to attributes cells
text
binary - Observe binary attributes in HEX format

### Edit Single Attribute Value

Simple edit of attributes values of the attribute types provided by Yahor: Binary, Boolean, Integer, Distinguished Name, Directory String, IA5 String, Object Identifier, Octet String, Telephone Number.
Add new attribute
Delete attribute
Color marks for editable (black), read-only (dark gray) or changed (red) data

Attributes of single existing entity of DIT can be edited.

Editing capabilities for the attributes' names and types are restricted by selected scheme, for the attributes' values - by attribute type.

* Modify attribute value
** Text
** Generalised Time
* Modified attribute value is saved to the server

Remains:
* Editing the next attribute types: Generalised Time
* New attribute names are not checked
* Modified data are not saved to the server



### Edit single entity of LDAP tree

### Complex Search

Search LDAP attributes

### Edit DIT Entry Attributes

* Add attribute
** Dropdown with available attribute names according Entry Classes
* Delete attribute
** MAY attributes can be deleted
** MUST attributes can't be deleted
* Show objectClasses for attribute
     
Edit attributes should be done according schema (MAY/MUST cases) - , 
Attribute name is selected once for MAY attributes

### [UC: Browse Attributes](https://github.com/Shcherbich/QLdapEditor/labels/UC%3A%20Browse%20Attributes)

The system shall display the following types of attributes:
* Binary - as HEX string
* Boolean - as?
* Integer - as?
* Distinguished Name - as?
* Directory String
* IA5 String
* Object Identifier
* Octet String
* Telephone Number



### UC: Edit Entity

* Create Entity
  * Select Structural ObjectClass
* Edit Entity
  * Apply Axillary ObjectClass
  * Remove Axillary ObjectClass
  * Create Attribute
  * Delete Attribute 
* Delete Entity
* Delete DIT branch


### UC Attribute Display

Attributes for LDAP entities might have text or binary format

Text attributes shall be displayed as key-value pairs

For Binary types, just HEX view is implemented for MVP release


ll application
To be accepted
Test Cases, testing
-
Connect to LDAP server (simple authentication)
To be accepted
Test Cases, testing
Known limitations:
* Automatic/manual reconnect is not implemented
* Connection is always established using server LDAP tree root instead of user-set base DN
Connect to LDAP server (SSL/TLS authentication)
Postponed
-
-
Observe text attributes
To be accepted
Test Cases, testing, stabilization


-
Observe binary attributes
To be accepted
Test Cases, testing, stabilization

-
Complex searching
To be accepted
Test Cases, testing, stabilization.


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