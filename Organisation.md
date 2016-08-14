An organisation consists of companies, offices, departments and users. Offices and departments belong to a company, and users belong to both an office and a department. Users of a single department do not have to all reside in the same office.
Users can also report to other users. So there are several hierarchies for each company.

Companies have a name, address, telephone number and fax number. If an address is specified then a map showing the location is rendered in the detail view for the company.

Offices also have a name, address, telephone number and fax number. Departments do not have an address, but instead have a description, as well as name, telephone number and fax number.

Users have the following properties;
* Username
* Display Name
* Job Title
* Description
* Email Address
* Telephone Number
* Extension Number
* Fax Number
* Mobile Number

User data can be synchronized from active directory. Users can also be cobalt system users, in which case the also have a password and domain. When logging in to Cobalt, users can authenticate against either an LDAP server, or locally against the cobalt database. Cobalt users can also have roles assigned to them, such as the technician or admin roles. All users have the built-in default role of users. Any user browsing the cobalt system that is not logged in assumes the role of guest. 