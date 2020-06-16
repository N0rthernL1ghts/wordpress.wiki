# WordPress Core Updates

Core updates are disabled because containers are immutable, and updated core files wouldn't be saved persistently. 
This would most certainly render site broken due to inconsistencies between database, other components, and core itself. 

In order to update your WordPress container, please pull our latest image and recreate the container. 