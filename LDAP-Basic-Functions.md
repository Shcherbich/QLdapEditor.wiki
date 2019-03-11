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

1. Connect to LDAP server (simple authentication)
2. Automatic/manual reconnect (TCP-connection was broken) is implemented 
3. SSL/TLS with CA Server certificate and LDAP user/password

#### Sample to configure client host: 
##### 3.1. On Samba AD server
Copy CA certfile from SambaAD to local strage. <br>
By dafault, it is **ca.pem** file and <br> it is located in **/usr/local/samba/private/tls**
##### 3.2. On client host
For the server to be resolved by name:
Run **sudo nano /etc/hosts**. <br>
Add string **192.168.75.51 dc01.sc4i.local** <br>
Save<br>

Copy ca.pem to trusted location '/etc/pki/ca-trust/source/anchors/'<br>
**sudo cp ca.pem /etc/pki/ca-trust/source/anchors/**

Update host state<br>
**sudo update-ca-trust extract**<br>

Done.<br>
Try to connect woth TLS option ...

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

Attribute types supported by current version.

|Numeric OID|Description|Formats|
|---|---|---|
|1.3.6.1.4.1.1466.115.121.1.5|Binary|Binary data|
|1.3.6.1.4.1.1466.115.121.1.7|Boolean|TRUE, FALSE|
|1.3.6.1.4.1.1466.115.121.1.12|Distinguished Name|Sequence of attribute type and value pairs|
|1.3.6.1.4.1.1466.115.121.1.15|Directory String|UTF-8 characters |
|1.3.6.1.4.1.1466.115.121.1.24|Generalized Time|yyyymmddhhmmss.ffffff (local time)|
|---|---|yyyymmddhhmmss.ffffffZ (Coordinated Universal Time)|
|---|---|yyyymmddhhmmss.ffffff-hhmm (Time zone west)|
|---|---|yyyymmddhhmmss.ffffff+hhmm (Time zone east)|
|---|---|The seconds (ss) and microseconds (ffffff) can be omitted and defaults to 0. |
|1.3.6.1.4.1.1466.115.121.1.26|IA5 String|IA5 characters (commonly known as 7-bit ASCII)|
|1.3.6.1.4.1.1466.115.121.1.27|Integer|+/- 62 digit integer|
|1.3.6.1.4.1.1466.115.121.1.38|Object Identifier|Name or numeric object identifier|
|1.3.6.1.4.1.1466.115.121.1.40|Octet String|Octet data|
|1.3.6.1.4.1.1466.115.121.1.50|Telephone Number|Printable string (alphabetic, digits, ', (, ), +, ,, -, ., /, :, ?, and space) and "|


Other attribute types.

|Numeric OID|Description|
|---|---|
|1.3.6.1.4.1.1466.115.121.1.6|Bit String|
|1.3.6.1.4.1.1466.115.121.1.8|Certificate|
|1.3.6.1.4.1.1466.115.121.1.9|Certificate List|
|1.3.6.1.4.1.1466.115.121.1.10|Certificate Pair|
|1.3.6.1.4.1.1466.115.121.1.11|Country String|
|1.3.6.1.4.1.1466.115.121.1.14|Delivery Method|
|1.3.6.1.4.1.1466.115.121.1.21|Enhanced Guide|
|1.3.6.1.4.1.1466.115.121.1.22|Facsimile Telephone Number|
|1.3.6.1.4.1.1466.115.121.1.23|Fax|
|1.3.6.1.4.1.1466.115.121.1.25|Guide|
|1.3.6.1.4.1.1466.115.121.1.28|JPEG|
|1.3.6.1.4.1.1466.115.121.1.33|MHS OR Address|
|1.3.6.1.4.1.1466.115.121.1.34|Name And Optional UID|
|1.3.6.1.4.1.1466.115.121.1.36|Numeric String|
|1.3.6.1.4.1.1466.115.121.1.39|Other Mailbox|
|1.3.6.1.4.1.1466.115.121.1.41|Postal Address|
|1.3.6.1.4.1.1466.115.121.1.42|Protocol Information|
|1.3.6.1.4.1.1466.115.121.1.43|Presentation Address|
|1.3.6.1.4.1.1466.115.121.1.44|Printable String|
|1.3.6.1.4.1.1466.115.121.1.49|Supported Algorithm|
|1.3.6.1.4.1.1466.115.121.1.51|Teletex Terminal Identifier|
|1.3.6.1.4.1.1466.115.121.1.52|Telex Number|
|1.3.6.1.4.1.1466.115.121.1.53|UTC Time|