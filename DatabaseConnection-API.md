Deals with connecting to the database to retrieve or update information relating to contacts and providing this information to the UI.

<a name="DatabaseConnection.getContactDetails"></a>

### DatabaseConnection.getContactDetails(id, ab)
Gets a contact from the database by id and provides details to the UI

| Param | Type | Description |
| --- | --- | --- |
| id | <code>Integer</code> | The id of the contact to retrieve |
| ab | <code>AddressBook</code> | The addressbook UI component |

<a name="DatabaseConnection.updateContact"></a>

### DatabaseConnection.updateContact(contact, ab)
Updates a contact in the database with changed information and updates the UI

| Param | Type | Description |
| --- | --- | --- |
| contact | <code>Contact</code> | The contact to update |
| ab | <code>AddressBook</code> | The addressbook UI component |

<a name="DatabaseConnection.loadInContacts"></a>

### DatabaseConnection.loadInContacts(ab)
Loads in the name, id and photo of all contacts in the database and provides this to the UI

| Param | Type | Description |
| --- | --- | --- |
| ab | <code>AddressBook</code> | The addressbook UI component |

<a name="DatabaseConnection.export"></a>

### DatabaseConnection.export(selectedIds)
Exports contacts with the given ids

| Param | Type | Description |
| --- | --- | --- |
| selectedIds | <code>Array.&lt;Integer&gt;</code> | The ids of the contacts to be exported |

<a name="DatabaseConnection.deleteContact"></a>

### DatabaseConnection.deleteContact(selectedIds, ab)
Deletes a contact from the database and the UI

| Param | Type | Description |
| --- | --- | --- |
| selectedIds | <code>Array.&lt;Integer&gt;</code> | The ids of the contacts to be exported |
| ab | <code>AddressBook</code> | The addressbook UI component |
