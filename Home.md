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

##Restricted tokens

##Create/add a task
The _add_ command token comes in the following variations:
a | add | new | create

    _add_ <task name>
    _add_ <task name>; by <date>
    _add_ <task name>; from <start date> to <end date>

##Update a task's field
The _update_ command token comes in the following variations:
u | upd | update | edit

    _update_ <task field specifier> <task UID> <new value>

##Delete a task
The _delete_ command token comes in the following variations:
d | del | delete | rm | remove

    _delete_ <task UID>

##Exit program
The _exit_ command token comes in the following variations:
q | quit | exit

    _exit_