## Data Models Setup
Create new class inside Data tab:  
![screenshot](https://i.imgur.com/Kobyk8U.png?1)  
  
Create new class inside Data tab:  
![screenshot](https://i.imgur.com/Kobyk8U.png?1)  
  
There are some special function predefined class available The User class is the most likely to be used.  
![screenshot](https://i.imgur.com/2ISRYZj.png)  
Just pick custom class to define our regular models.  
  
More columns can be added to any exist class include the special predefined one.  
![screenshot](https://i.imgur.com/YmZgeWM.png)  
For relationship between each class there is Pointer and Relation column type to choose from Relation is suitable for many to many relationship Pointer otherwise.  
We can define the relationship just from belonged model parse will take care of another direction by default.  
  
Seed data can be added manually we refer to other model by objectId in relation or pointer field.
![screenshot](https://i.imgur.com/07mmEWf.png)  
  
Also watch out ACL field (Access control) when seeding the database  
![screenshot](https://i.imgur.com/msqv5No.png)  

## REST API