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

### FirstName 
`public string FirstName { get; set; }`

The users First Name
### LastName
`public string LastName { get; set; }`

The users Last Name
### DOB
`public DateTime DOB { get; set; }`

The users Date of Birth
### Gender
`public string Gender { get; set; }`

The users Gender
### Email Address
`public string EmailAddress { get; set; }`

The users Email Address
### Mobile Phone
`public_ _string_ MobilePhone { get; set; }`

The users Phone number