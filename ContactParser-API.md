Deals with parsing between formats required for displaying contacts in the UI and the vCard stored in the database. Also provides functions for updating/modifying the two formats in response to user changes.

<a name="ContactParser.createEmptyContactSections"></a>

### ContactParser.createEmptyContactSections(contactSections)
Clears all information about a contact held in the main panel

| Param | Type | Description |
| --- | --- | --- |
| contactSections | <code>Array</code> | Infomation to clear |

<a name="ContactParser.createEmptyPersonalSection"></a>

### ContactParser.createEmptyPersonalSection(details)
Clears all information about a contact held in the header

| Param | Type | Description |
| --- | --- | --- |
| details | <code>Array</code> | Infomation to clear |

<a name="ContactParser._parseProperty"></a>

### ContactParser._parseProperty(property, cProperty, tProperty, cSections, tSections, pField, tpField, jCardIndex)
Parses a single property of a contact vCard for the UI

| Param | Type | Description |
| --- | --- | --- |
| property | <code><[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code> | The property to parse |
| cProperty | <code>Array</code> | Contact property in UI |
| tProperty | <code>Array</code> | Temporary contact property in UI (for editing purposes) |
| cSections | <code>Array</code> | Contact sections in UI |
| tSections | <code>Array</code> | Temporary contact sections in UI (for editing purposes) |
| pField | <code>Array</code> | Personal details of contact fields in UI header |
| tpField | <code>Array</code> | Temporary personal details of contact fields in UI header (for editing purposes) |
| jCardIndex | <code>Integer</code> | Index of the jCard which the property belongs to |

<a name="ContactParser._addPersonalDetail"></a>

### ContactParser._addPersonalDetail(pField, tpField, type, jCardIndex, cProperty, tProperty, content)
Adds a personal property to the personal and temporary contact fields for the UI header of a contact

| Param | Type | Description |
| --- | --- | --- |
| pField | <code>Array</code> | Personal details of contact fields in UI header |
| tpField | <code>Array</code> | Temporary personal details of contact fields in UI header (for editing purposes) |
| type | <code>string</code> | The type of personal detail |
| jCardIndex | <code>Intger</code> | Index of the jCard which the detail belongs to |
| cProperty | <code>[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code> | Contact property in UI header |
| tProperty | <code>[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code> | Temporary contact property in UI header (for editing purposes) |
| content | <code>string</code> | The content of the property |

<a name="ContactParser._addFieldProperty"></a>

### ContactParser._addFieldProperty(index, currentOption, content, sections, jCardIndex, property)
Adds a property to the appropriate contact section for displaying the contact in the UI

| Param | Type | Description |
| --- | --- | --- |
| index | <code>Integer</code> | The index of the contact section to add to |
| currentOption | <code>string</code> | The option type associated with the property |
| content | <code>string</code> | The content of the property |
| sections | <code>Array</code> | The sections of the contact |
| jCardIndex | <code>Integer</code> | Index of the jCard which the detail belongs to |
| property | <code>[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code> | Property to add |

<a name="ContactParser.updateContent"></a>

### ContactParser.updateContent(ab, index, fieldID, content)
Updates the value of an existing property that is from a contact section

| Param | Type | Description |
| --- | --- | --- |
| ab | <code>AddressBook</code> | The addressbook UI component |
| index | <code>Integer</code> | The index of the temporary contact section to update |
| fieldID | <code>Integer</code> | The index of the field in the temporary contact section to update |
| content | <code>string</code> | The content to update the property with |

<a name="ContactParser.updatePersonalDetail"></a>

### ContactParser.updatePersonalDetail(ab, detail, content)
Updates the value of an existing property that is a personal detail

| Param | Type | Description |
| --- | --- | --- |
| ab | <code>AddressBook</code> | The addressbook UI component |
| detail | <code>string</code> | The detail to update |
| content | <code>string</code> | The content to update the property with |

<a name="ContactParser.updateOption"></a>

### ContactParser.updateOption(ab, option, index, fieldID)
Updates the option associated with a property

| Param | Type | Description |
| --- | --- | --- |
| ab | <code>AddressBook</code> | The addressbook UI component |
| option | <code>string</code> | The option to update to |
| index | <code>Integer</code> | The index of the temporary contact section to update |
| fieldID | <code>Integer</code> | The index of the field in the temporary contact section to update |

<a name="ContactParser.updateProfileImage"></a>

### ContactParser.updateProfileImage(ab, image)
Updates the profile image of a contact

| Param | Type | Description |
| --- | --- | --- |
| ab | <code>AddressBook</code> | The addressbook UI component |
| image | <code>Blob</code> | The new image for the contact |

<a name="ContactParser.removeContactDetail"></a>

### ContactParser.removeContactDetail(tempContact, tempSectionIndex, tempSections, propertyID, ab)
Removes a property from a contact

| Param | Type | Description |
| --- | --- | --- |
| tempContact | <code>Contact</code> | The temporary contact (for editing purposes) to be modified |
| tempSectionIndex | <code>Integer</code> | The index of the temporary section of a contact to add to |
| tempSections | <code>Array</code> | All sections of the contact |
| propertyID | <code>Integer</code> | The id of the property to be removed |
| ab | <code>AddressBook</code> | The addressbook UI component |

<a name="ContactParser.addContactDetail"></a>

### ContactParser.addContactDetail(tempContact, tempSectionIndex, tempSections, ab)
Adds a new property to a contact

| Param | Type | Description |
| --- | --- | --- |
| tempContact | <code>Contact</code> | The temporary contact (for editing purposes) to be modified |
| tempSectionIndex | <code>Integer</code> | The index of the temporary section of a contact to add to |
| tempSections | <code>Array</code> | All sections of the contact |
| ab | <code>AddressBook</code> | The addressbook UI component |

<a name="ContactParser.rename"></a>

### ContactParser.rename(id, name, contactsList)
Renames a contact on the sidebar

| Param | Type | Description |
| --- | --- | --- |
| id | <code>Integer</code> | The id of the contact to be renamed |
| name | <code>string</code> | The new name of the contact |
| contactsList | <code>Array</code> | The list of contacts displayed on the sidebar |

<a name="ContactParser.deleteContact"></a>

### ContactParser.deleteContact(contactsList, id) ⇒ <code>Array</code>
Deletes a contact from the sidebar

**Returns**: <code>Array</code> - contactsList The list of contacts with the desired contact removed

| Param | Type | Description |
| --- | --- | --- |
| contactsList | <code>Array</code> | The list of contacts displayed on the sidebar |
| id | <code>Integer</code> | The id of the contact to be deleted |

<a name="ContactParser.saveContactPersonalDetails"></a>

### ContactParser.saveContactPersonalDetails(tpSection, pSection, tempContact, contactsList, name, id)
Saves the contact details from the temporary details for the UI

| Param | Type | Description |
| --- | --- | --- |
| tpSection | <code>Array</code> | The temporary details to save |
| pSection | <code>Array</code> | The permanent details to save to |
| tempContact | <code>Contact</code> | The temporary contact to save |
| contactsList | <code>Array</code> | The list of all contacts |
| name | <code>string</code> | The name of the contact before editing |
| id | <code>Integer</code> | The id of the contact being saved |

<a name="ContactParser.saveContactPhotoToContactsList"></a>

### ContactParser.saveContactPhotoToContactsList(contactsList, tempContact, id)
Saves the image of a contact to the sidebar/contacts list

| Param | Type | Description |
| --- | --- | --- |
| contactsList | <code>Array</code> | The list of all contacts |
| tempContact | <code>Contact</code> | The temporary contact to save |
| id | <code>Integer</code> | The id of the contact being saved |

<a name="ContactParser.saveContactSections"></a>

### ContactParser.saveContactSections(tSections, cSections, contact)
Saves the contact sections from the temporary sections for the UI

| Param | Type | Description |
| --- | --- | --- |
| tSections | <code>Array</code> | The temporary sections of the contact to save |
| cSections | <code>Array</code> | The permanent sections of the contact to save to |
| contact | <code>Array</code> | The contact to save |

<a name="ContactParser.cancelContactEdit"></a>

### ContactParser.cancelContactEdit(ab)
Cancels the editing of a contact and resets the temporary fields to the original set of fields

| Param | Type | Description |
| --- | --- | --- |
| ab | <code>AddressBook</code> | The addressbook UI component |

<a name="ContactParser.findCloneProperty"></a>

### ContactParser.findCloneProperty(property, contact) ⇒ <code>[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code>
Finds a property within a contact

**Returns**: <code>[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code> - property - the identical found property

| Param | Type | Description |
| --- | --- | --- |
| property | <code>[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code> | The property to find |
| contact | <code>Contact</code> | The contact to search through |

<a name="ContactParser.equals"></a>

### ContactParser.equals(element, index)
Checks if two properties are identical

**this**: <code>Array</code>

| Param | Type | Description |
| --- | --- | --- |
| element | <code>[Property](http://mozilla-comm.github.io/ical.js/api/ICAL.Property.html)</code> | The property to check |
| index | <code>Integer</code> | The index of the other property |
