Welcome to the Spring-Security-Demo wiki!

On Commit **b70c994**, We made insert into table for admin user:

> insert into users (username, password, enabled) values ("admin", "admin", true);

> insert INTO authorities (username, authority) values ("admin","ROLE_ADMIN");

> insert INTO authorities (username, authority) values ("admin","ROLE_USER");

On Commit **b36e87e**, we updated password of user rishabh to MD5 hashed key.
>UPDATE users set password = "5ebe2294ecd0e0f08eab7690d2a6ee69" where username = "rishabh"
