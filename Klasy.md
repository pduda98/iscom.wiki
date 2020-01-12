# KLASY

## Admin // Mod // User
### metody
* User addMod(int mod_id)
* User deleteMod(int mod_id)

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
* int id
* string name
* int admin_id

## Handler
* <template> get()
* <template> add()
* boolean delete(int id)

## Message
### pola
* long message_id
* string content
* int group_id
* int sender_id
* Date date
* int number_of_message

## MessageHandler  // Handler
### metody
* Message getMessageByDate(Date data_start, Date data_end)
* Message addMessage(string messgae, Picture[] pictures, int group_id)
* boolean deleteMessage(int id)

## Mod  // User
### metody
* string changeGroupName(string groupName)
* User addUser(int id_user)
* User deleteUser(int id_user)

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
* int id
* string login
* string password
* string profil_picture_address
### metody
* Group createGroup()
* User addFriend(int user_id) 
* User deleteFriend(int user_id) 
* boolean actualiseDescription(string description)
* boolean actualiseProfilPicture(string address_on_server)

## UserHandler  // Handler
### metody
* User getUser(id int)
* int removeUser(int id)
* User updateUser(int id)