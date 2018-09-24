## SCRUM
### Scrum Master
In Start_Finance the scrum master is a member of the agile development team. Team members report to the scrum master at the end of each sprint. The scrum master provides feedback and resolves issues that have occurred throughout the sprint.
### Sprint
Basic time interval of development in the SCRUM methodology. Due to the short nature of Start_Finance sprints will only last 7 days.
***
## Shopping List
A form which maintains (adds, updates and deletes) shopping list items in the shopping list.
The Shopping list is required to maintain a shoppingListID, shopName, shopDate, itemName and priceQuoted.
### Shop Name
`public string shopName { get; set; }`

The name of the shop from where you will buy the item.
### Shop Date
`public DateTime shopDate { get; set; }`

When you will buy the item.
### Item Name
`public string itemName { get; set; }`

The name of the item to buy.
### Price Quoted 
`public double priceQuoted { get; set; }`

The expected price of the item.
***
## Personal Info
A form which maintains (adds, updates and deletes) personal info.
Personal Info is required to maintain PersonalID, FirstName, LastName, DOB, Gender, EmailAddress and MobilePhone.
### Personal ID 
`public int PersonalID { get; set; }`

Personal ID associated with the person.
### FirstName 
`public string FirstName { get; set; }`

The First Name of the person with relation to their Personal ID.
### LastName
`public string LastName { get; set; }`

The Last Name of the person connected to their Personal ID.
### DOB
`public DateTime DOB { get; set; }`

The Date of Birth of the person with relation to their Personal ID.
### DOBString
`public string DOBString {get; set; }`

The String containing the shortdate version of DOB. 
### Gender
`public string Gender { get; set; }`

The Gender of the person with relation to their Personal ID.
### Email Address
`public string EmailAddress { get; set; }`

The Email Address of the person with relation to their Personal ID.
### Mobile Phone
`public string MobilePhone { get; set; }`

The Phone number of the person with relation to their Personal ID.
### Convert to ShortDate
`public void convertDateToShortDate()`

The method called to convert a string containing timedate to shortdate
### ShortDate
The shortdate is a string where only the day, month and year are stored as opposed to using a datetime where day,month,year, hour, minutes and seconds are stored. 