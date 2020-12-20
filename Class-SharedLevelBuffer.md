
## Fields in the class

* private String id - the ID 
* private int level - the level

## Constructor Summary

* public SharedLevelBuffer() - the default constructor
* public SharedLevelBuffer(String id,int level) - constructor with ID and level

## Methos in the summary

* public String getId() - return the ID
* public void setId(String id) - set the ID
* public void setLevel(int level) - set the level

## example of use of  shared level buffer 

SharedLevelBuffer slb = new SharedLevelBuffer("322",5);

// now in the levelbuffer there there is 322 id and 5 as the level 

slb.getId();// to get the id 

slb.setLevel(3); // to set the level 

