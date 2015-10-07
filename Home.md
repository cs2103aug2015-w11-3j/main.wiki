Welcome to the main wiki!

#Process flow
     UI -> 
           Logic -> 
                     Parser 
                 <-  Parser 
           Logic 
           Logic           ->
                              Storage
                           <- Storage
           Logic
     UI <-  

#Task Classification Rules
**Floating** are tasks without both *Start* and *End* date/time

**Deadline** are tasks without a *Start* date/time

**Event** are tasks that have *Start* and *End* date/time 

#Celebi object variables
**Name** is the task name ````String````

**Description** is the additional information on the task : ````String````

#v0.1 command formats
##Create/add a task
The _add_ command token comes in the following formats:
a | add | new | create

    _add_ <task name>
    _add_ <task name>; by <date>
    _add_ <task name>; from <start date> to <end date>

##Update a task's field
    