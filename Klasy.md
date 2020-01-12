# KLASY

## Admin // Mod // User
### metody
* User addMod(string mod_id)
* User removeMod(string mod_id)

## Date 
### pola
* int day
* int month
* int year
* int hour
* int minute
* int second
* int milisecond

## Group
### pola
* string id
* string name
* string admin_id

## Handler
### metody
* <template> get()
* <template> add()
* boolean remove(string id)

## Message
### pola
* string message_id
* string content
* string group_id
* string sender_id
* Date date
* int number_of_message

## MessageHandler  // Handler
### metody
* Message getMessageByDate(Date data_start, Date data_end)
* long addMessage(string message, string group_id, Picture[] pictures)
* boolean removeMessage(string id)

## Mod  // User
### metody
* string changeGroupName(string groupName)
* User addUser(string id_user)
* User removeUser(string id_user)

## Picture
### pola
* string address_on_server

## Test
### pola
* <template> value
* <template> result
### metody
// tutaj bedzie tyle metod ile metod w calym programie

## User
### pola
* string id
* string login
* string password
* string description
* string profil_picture_address
### metody
* Group createGroup()
* User addFriend(string user_id) 
* User removeFriend(string user_id) 
* boolean actualiseDescription(string description)
* boolean actualiseProfilPicture(string address_on_server)

## UserHandler  // Handler
### metody
* User getUser(string id)
* string removeUser(string id)
* User updateUser(string id)