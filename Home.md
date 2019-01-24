## User Stories

### Observe LDAP Tree

Test Cases, testing, stabilization.

To be accepted
Test Cases, testing


### US: Edit DIT Entry

* Add attribute
** Dropdown with available attribute names according Entry Classes
* Delete attribute
** MAY attributes can be deleted
MUST attributes can't be deleted
* Modify attribute value:
* Modified DIT Entry is saved to the server
* Show objectClasses for attribute
     
·         
·         Edit attributes should be done according schema (MAY/MUST cases) - , 
·         Attribute name is selected once for MAY attributes
·         
·         Usability improvements
·         Editing the next attribute types: Generalized Time
·         Test Cases, testing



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