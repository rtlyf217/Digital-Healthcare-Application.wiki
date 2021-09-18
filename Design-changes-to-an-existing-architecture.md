# Aim : As per new requirements are specified by client, analyze if the current architecture could support them.

**Action** : As a part of peer review, Analyze & change architecture design if necessary.

**Existing architectural descriptions of the current system** :  

![](https://cdn.theforage.com/vinternships/companyassets/xhih9yFWsf6AYfngd/FdzpifqhgauZCbxQ7/x.png)

**Colleague’s suggested integration with a partner hospital** :

![](https://cdn.theforage.com/vinternships/companyassets/xhih9yFWsf6AYfngd/FdzpifqhgauZCbxQ7/12.png)

Peer review 


_Need for additional services to book appointments with psychiatrists and nutritionists_

**Review** : 
None required , existing design will work, slots must be provided by psychiatrists and nutritionists
Booking and availability doesn't differ between different types of specialists. The same structure works for them all. A better name for book doctor could be something more general; e.g. book appointment.


Patients and personnel could use the same user interface, both seeing functionality they would never need. However, having a different view for each type of user helps to design clear user interfaces, where only necessary functionality is included for each actor.


_Existing Design : Integration between External Data Service of both Digital healthcare and Partner Hospital will take place **once a day**_

**Review** : 
Automatic request from External Data Service of Digital Healthcare must be sent to keep updated with data.
This way Digital Healthcare doesn’t have to know how data is stored in the partner hospital. They only need to know what kind of request to send to them and the data format to expect on their response.

Potential Challenges than can be anticipated with this type of integration ?

* Data is transferred almost everyday despite sometimes not being in requirement of 
This is a potential problem and needs closer analysis. 
The data here is personal data, and there must always be a proper reason for transferring and storing it, and approvals are needed from the patients themselves.

* Make sure Partner Hospital responds to the requests sent.