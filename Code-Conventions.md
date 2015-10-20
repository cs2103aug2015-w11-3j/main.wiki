# Coding Conventions to be used when coding Celebi!

To ensure consistency with the current coding conventions and Java's recommended conventions used, we strongly suggest you to follow these conventions.

Link to coding convention below

<https://docs.google.com/document/pub?id=1iAESIXM0zSxEa5OY7dFURam_SgLiSMhPQtU0drQagrs&embedded=true>

***
tl;dr? Important highlights below
### Enums and constants
Have the variable name/enums to be all caps

    private final String MSG_HELP = "HELP ME?!";

    public enum HowDerp{
        NOT, VERY, EXTREMELY, DERPISH
    }
### Tabs vs Space

>Use only spaces, 4 space per tab

<https://alextheedom.wordpress.com/code-and-stuff/how-do-i-change-eclipse-to-use-spaces-instead-of-tabs/>

### Line Spacing & switch cases

>Methods are to be separated by one line

    void foo(){
    }
    
    void bar(){
        switch (condition) {
          case ABC :
            statements;
            // Fallthrough
          case DEF :
            statements;
            break;
          case XYZ :
            statements;
            break;
         default :
            statements;
            break;
    }

### Method modifiers

>Order them as follows

    public static abstract synchronized final native foo()

### Variable array type declaration

>[] specifier is together with variable type

    int[] a = new int[20]; // Not int a[];


### Class and Interface declaration


    import classes;
    
    <Class level Documentation>
    
    public abstract class interface Foo implements Celebi throws Exception {

    // Static variables
    public static type variables
    protected static type variables
    static type variables
    private static type variables
    
    // Non static variables (i.e. class variable)
    public type variable
    protected type variables
    type variables
    private type variables

    // Constructor before other methods
    public abstract Foo(){
    }

    // Public methods

    // Other methods
