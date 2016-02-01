# **Java Source Files**
Each Java source file must contain a single public class or interface. Source files must have the following ordering:
* Beginning comments
* Package and Import statements
* Class Header and Declaration
* Method Headers and Declarations

# **Beginning Comments**
At the beginning of each source file, a comment that contains the filename of the source file must be entered as a comment. Note that the filename must also match the class name.

# **Package and Import Statements**
The first non-comment line of most Java source files must be a package statement, followed by the import statements. 
          package java.awt;
     import java.awt.peer.CanvasPeer;

# **Class Headers and Declaration**
All source files should contain a C-style comment that lists the class name, inheritance, attributes, methods, functionality, visibility, version, and the statement which declares the class.
/*******************************************************
 *  Class name:
             *  Inheritance:
             *  Attributes:
             *  Methods:
             *  Functionality:
             *  Visibility:
 *  Version:  
*******************************************************/
            
public class ClassName

# **Method Headers and Declarations**
Every method included in a class should first contain a comment that lists the following:  method name, inheritance, attributes, precondition, postcondition, functionality, visibility, parameter/s, return value, and requirement number which it supports, if any.
/*******************************************************
 *  Method name:
        	 *  Inheritance:
        	 *  Attributes:
        	 *  Precondition:
        	 *  Postcondition:
        	 *  Functionality:
        	 *  Visibility:
        	 *  Parameter/s:
        	 *  Return Value: 
*******************************************************/

# **Indentation**
Four (4) spaces or one (1) tab must be the unit/s of indentation.

# **Naming Conventions**
Meaningful names must be used for both classes, methods and variables. Names that may appear to be longer than usual may be abbreviated as long as the context and function is still understandable.

int iSchoolIdentificationNumber; //use int iSchoolIdNumber; instead

If acronyms are involved in naming, only the first letter must be capitalized.

int iSchoolIDNumber; //use int iSchoolIdNumber; instead

Nouns must be used in naming classes and variables, nouns or adjectives in naming interfaces, and verbs in naming methods. Class names and interface names must be capitalized. Variable and method names must be in mixed case, with the first letter in lowercase and the first letter of each internal word in uppercase. Usage of uppercase together with underscores to separate each word, if any, is only applicable in naming constants. Single letter identifiers must be used in counters in loops only.

	public class StudentFinder //classes
int schoolIdNumber; //variables
interface StudentFilter; //interfaces
getNumber(); //methods
final int MAX_COUNT = 500; //constants
int i; //single letter identifiers

# **Comments: Detailed**
## **Block Comments**
Block comments, used to provide descriptions of files, methods, data structures and algorithms, may be used at the beginning of each file and before each method. Block comments inside a function or method should be indented to the same level as the code they are referring to. All block comments must be preceded and followed by a blank space to have it set apart from the rest of the code.

/*******************************************************
 * This is a block comment.
 *******************************************************/

## **Single-Line Comments**
An option to use short comments on a single line is available, provided that it should be indented to the level of the code that follows. If a comment can't be written in a single line, it should follow the block comment format instead.

if (condition) {

    /* Code for the condition here. */
    
}
 
## **Trailing Comments**
Another option on adding comments is to add one on the same line as the code they describe. These comments, however, must be shifted far enough to separate them from the statements. If more than one trailing comment is present on the whole code, all must be shifted to the same tab setting.

if (a == 0) {
    return TRUE;            /* special case */
} else {
    return isPrime(a);      /* works only for odd a */
}

## **End-Of-Line Comments**
A double slash (//) can also be used to make a comment on a code. It can be used to comment out either a complete line or only a partial line. On text comments, it should not be used on consecutive multiple lines. On sections of code, it can be used in consecutive multiple lines for commenting them out.

if (foo > 1) {

    // Do a double-flip.
    ...
}
else {
    return false;          // Explain why here.
}
//if (bar > 1) {
//
//    // Do a triple-flip.
//    ...
//}
//else {
//    return false;
//}
