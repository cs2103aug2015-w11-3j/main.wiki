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

##Restrictions on command tokens

### Task UID
Represents the index of the task visible to the user through the UI.
May not be the same as the actual task's unique id.
Used to specify a single task for processing.

    <task uid> = Integer range:[0,2^31)

### Task name

    <task name> = String, disallowed chars = {line breaks, ';'}

### Task field identifiers
A String to specify a specific task data field for processing.
Mappings of all allowed <task field identifiers> to their corresponding task fields are shown below

    <task field identifier> = no whitespace, accepted values below
    
    <Celebi Field> <-- <task field identifier>
    Name           <-- "name"
    Start date     <-- "start" | "from"
    End date       <-- "end" | "till" | "until" | "due"

### Date string formats
Allowed formats to specify dates in all commands.

_Convenience_:

    "now" = current date
    "tmr"|"tomorrow" = now + 24h
    "next week" = now + 7*24h
    
_Absolute_ format:

    <delimiter> = <DL> = '_'|'-'|' '|'/'|'.'|
    <12-hour hh>:<minutes mm><DL><AM/PM><DL><day><DL><month><DL><year>
    <24-hour hh>:<minutes mm><DL><day><DL><month><DL><year>

_Absolute examples_:

    07:45 pm 07-10-2015
    19:50 07/10/2015
    (time) (date)

##Create/add a task
The _add_ command token comes in the following variations:
a | add | new | create

    _add_ <task name>
    _add_ <task name>; by|due <date>
    _add_ <task name>; from|start <start date> to|till|end|until|due <end date>

##Update a task's field
The _update_ command token comes in the following variations:
u | upd | update | edit | set

    _update_ <task field specifier> <task UID> <new value>

##Delete a task
The _delete_ command token comes in the following variations:
d | del | delete | rm | remove

    _delete_ <task UID>

##Exit program
The _exit_ command token comes in the following variations:
q | quit | exit

    _exit_