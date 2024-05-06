Lab 9.1 - [Installing ownCloud](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Install-ownCloud)

**RT Ticket:** [#840](https://rttest.ict.op.ac.nz/Ticket/Display.html?id=840)

1. Getting issues with configuring the database

Apache web server works, but the admin setup isn't working

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/79fdc43b-2e55-4fb9-8ba9-7fcee6df0e77)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/7699edac-ea21-49d3-99a4-083caf88e1a3)

### **Solved:** the database config worked when I change the database host to "db-c"
- Also stop apache2 on the app server first, then start again, works better than just restarting it

and I can now login:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/91bca411-ee64-4134-9733-023e76f80157)






