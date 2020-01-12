# klasy

## Picture
### pola
* string address_on_server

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

## Date 
### pola
* int day
* int month
* int year
* int hour
* int minute
* int second
* int milisecond

## Mod
### metody
* string changeGroupName(string groupName)
* User addUser(int id_user)
* User deleteUser(int id_user)

## Group
### pola
* int id
* string name
* int admin_id

## Admin
### metody
* User addMod(int mod_id)
* User deleteMod(int mod_id)


## Message
### pola
* long message_id
* string content
* int group_id
* int 

## UserHandler
### pola
### metody

## MessageHandler
### pola
### metody
