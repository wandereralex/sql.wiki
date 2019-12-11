Original test case:<br>
https://www.testdome.com/questions/sql/users-and-roles/30706?visibility=1&skillId=17

**The following two tables are used to define users and their respective roles:**

**TABLE users**<br>
   id INTEGER NOT NULL PRIMARY KEY,<br>
   userName VARCHAR(50) NOT NULL

**TABLE roles**<br>
  id INTEGER NOT NULL PRIMARY KEY,<br>
  role VARCHAR(20) NOT NULL

The users_roles table should contain the mapping between each user and their roles. Each user can have many roles, and each role can have many users.

Modify the provided SQLite create table statement so that:
* Only users from the users table can exist within users_roles.
* Only roles from the roles table can exist within users_roles.
* A user can only have a specific role once.

**Solution:**

CREATE TABLE users_roles (<br>
  userId INTEGER not null,<br>
  roleId INTEGER not null,<br>
  CONSTRAINT users_roles_pk PRIMARY KEY (userid, roleid),<br>
  FOREIGN KEY (userId) REFERENCES users(id),<br>
  FOREIGN KEY (roleId) REFERENCES roles(id)<br>
);