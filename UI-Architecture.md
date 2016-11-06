The new UI is being developed using [REACT.js](https://facebook.github.io/react/).

Below shows the current architecture of the UI:
![UI_architecture](https://github.com/Thunderbird301/react-addon/blob/master/wiki-data/architecture1.PNG)

The current React hierarchy architecture formed from the current architecture above:
 ![hierarchy](https://github.com/Thunderbird301/react-addon/blob/master/wiki-data/react.PNG)

Addressbook:
Holds main functionalities that connect it's three children: Sidebar, Header and Contact Section.

Sidebar:
Holds search bar, import, export, selecting contacts functionalities. 

Contact Section:
Holds contact fields information, i.e. email, phone, address 
