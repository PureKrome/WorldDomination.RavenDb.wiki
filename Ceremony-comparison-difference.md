#Ceremony comparison difference

**NOTE**  
Left side == old / traditional way (with all the ceremony)  
Right side == new way using this library (with less ceremony)

Most of the ceremony is in the setup .. but there can also be a lot in the Assert if you are pretty kewl and check the results against the document store to -really- make sure things happened correctly. (eg. data was removed or udpated, etc).

Finally - it's not about reducing the lines of code (which can help, but isn't an accurate indicator). It's about making the code _easier_ to read so it's _easier_ to maintain.

###Arrange / Setup comparison
![Arrange](http://i.imgur.com/yksH8pN.png)

###Act
![Act](http://i.imgur.com/GerYq4i.png)

###Assert
![Assert](http://i.imgur.com/FTu2rLW.png)

All of this code is [available here in this gist](https://gist.github.com/PureKrome/b433a653d483c6a4699f).