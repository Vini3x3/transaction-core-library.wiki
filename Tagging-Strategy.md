To adapt the flexibility of NoSQL, tagging is the best approach to handle irregular data.  The application can use tags to process complex queries and new features if implemented wisely.  

Below is the tagging strategy for the system: 

### Custom Tag
It can be any tag - defined by user. 

### System Tag
All system tags must start with "SYS", a prefix only for System Tag.  

### Processable System Tag

Some system tags deliver more information, adopting the format below: 
`SYS:<tag>:<offset>`

Below are examples for system tag formats: 
* SCHEDULE: `SYS:SCHEDULE:<schedule task>`
* WALLET: `SYS:WALLET:<wallet>`
* INVEST: `SYS:WALLET:<investment plan>`
* TRANSFER: `SYS:TRANSFER:<source account>`
* REFERENCE: `SYS:REFERENCE:<related transaction>`
