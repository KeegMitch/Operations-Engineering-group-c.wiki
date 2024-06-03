Ticket [#912](https://rttest.ict.op.ac.nz/Ticket/Display.html?id=912)

**Date and Time Issued:** Tue Jun 04 09:19:38 2024

**Date and Time Resolved:** Tue Jun 04 09:59:53 2024

It appears that the MYPRIVATEDOCs files are in the database and inside owncloud when logged in: 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1b5633d1-426a-4172-987c-2fce8d9a9411)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0ec34fc1-dbf5-4272-b797-329247da11f4)


However, we did have some data loss during an sql attack that unfortunately we lost all our user accounts for, but we restored them using an older owncloud db backup and recreated all the users, with different passwords.

**Lesson Learned:** Always have different versions of an owncloud database backup, rather than just have the latest backup available