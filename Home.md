Welcome to the Spring-Security-Demo wiki!

On Commit **b70c994**, We made insert into table for admin user:

> insert into users (username, password, enabled) values ("admin", "admin", true);

> insert INTO authorities (username, authority) values ("admin","ROLE_ADMIN");

> insert INTO authorities (username, authority) values ("admin","ROLE_USER");
