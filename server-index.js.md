# Main functionality:
 
This file is to open a back-end node via Node.js protocol and allow a server to run on a local host. It will connect to a SQL database via postgres protocol.

## Function descriptions

removeChars(str) :  removes characters not needed for one of the objects we get from the database


executeSQLCommand(sqlCommand) : executes the param as an sql command, and returns result


UpdateInventory(itemCounts) : goes through each item, finds the ingrediants needed to make the item, and subtracts it from the inventory


countItemsSoldAndManageInventory(items_sold,itemCounts,employee,price) : Updates the transaction history, and calls UpdateInventory() with the proper params


parse_transaction(str) : Parses the transaction given from the front end, and then sends it to a function that adds the transaction to the transaction history table and also updates the inventory with the ingredients from the transaction




