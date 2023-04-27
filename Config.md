```

[MySQL]

host = "localhost"
port = "3306"
database = "bansystem"
user = "bansystem"
pass = "bansystem"

[Server]
lobbynamecontains = "lobby"

```

MySQL -> host = Server Address of your MySQL/MariaDB Server

MySQL -> port = The Port of your MySQL/MariaDB Server

MySQL -> database = What Database should be used to store the Data.

MySQL -> user = Your MySQL Username.

MySQL -> pass = Your MySQL Password.

Server -> lobbynamecontains = A Word that your lobby contain inside the velocity config. 
This is used to send the player to the Lobby when he is banned on a Single Server and not the Network.