
### UC Attribute Display

Attributes for LDAP entities might have text or binary format.
Text attributes shall be displayed as key-value pairs.
For Binary types, just HEX view is implemented for MVP release.

## User stories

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