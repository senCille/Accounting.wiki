# Object Pascal Style Guide

**Abstract:** This article documents our style for formatting Delphi code. It is based on the original document developed by the Delphi team, and published by Charles Calvert, but include our peculiar vision on some sections. This document don't pretend to be an academic vision, only shall to be the vision of the team develping scAccounting in senCille.es

## Object Pascal Style Guide

We don't want to force you to change your conventions, but we insist that all code that ships with scAccounting products follows these conventions. We strongly encourage you to follow these conventions when submitting code into any form of public repository.

Object Pascal is a beautifully designed language. One of its great virtues is its readability. These standards are designed to enhance that readability of Object Pascal code. When developers follow the simple conventions laid out in this guide, they will be promoting standards that benefit all Delphi developers by using a uniform style that is easy to read. Efforts to enforce these standards will increase the value of a developer's source code, particularly during maintenance and debugging cycles.

It goes without saying that these are conventions based primarily on matters of taste. Though we believe in, and admire the style promoted in these pages, we support them not necessarily because we believe they are right and others are wrong, but because we believe in the efficacy of having a standard which most developers follow. The human mind adapts to standards, and finds ways to quickly recognize familiar patterns, thereby assimilating meaning quickly and effortlessly. It is the desire to create a standard that will make reading code as simple as possible for the largest number of people that is behind this effort. If at first our guidelines seem strange to you, we ask you to try them for awhile, and then we are sure you will grow used to them over time. 

Before closing this introduction, I want to reiterate that on all source code related to scAccounting, these standards are the law. We want to present our code in a unified and easy to read style, and enforcing the rules in this guide is the simplest way to achieve that end.


## 1 Introduction
This document is not an attempt to define a grammar for the Object Pascal language. For instance, it is illegal to place a semicolon before an else statement; the compiler simply won't let you do it. As a result, I do not lay that rule out in this style guide. This document is meant to define the proper course of action in places where the language gives you a choice. I usually remain mute on matters that can only be handled one way.

## 1.1 Background
The guidelines presented here are based on the public portions of the scAccounting source. The scAccounting source should follow these guidelines precisely. If you find cases where the source varies from these guidelines, then these guidelines, and not the errant source code, should be considered your standard. Nevertheless, you should use the source as a supplement to these guidelines, at least so far as it can help you get a general feel for how your code should look.

# 2 Source Files
This paper only treats the formatting of DPR and PAS files.

## 2.1 Source-File Naming
If you are appending several words to create a single name, then it is best to use capital letters for each word in the name: MyFile.pas. This is known as **InfixCaps**, or **Camel Caps**. Extensions should be in lower case.

## 2.2 Source-File Organization
All Object Pascal units should contain the following elements in the following order:

1. Copyright/ID block comment 
1. Unit Name
1. Interface section
1. I mp l e me n t a t i o n
1. A closing end and a period.

At least one blank line should separate each of these elements.
Additional elements can be structured in the order you find most appropriate, except that the top of the file should always list the copyright first, the unit name second, then any conditional defines, compiler directives or include statements, then the uses clause:

    {*******************************************************} 
    {                                                       } 
    {             scAccounting by senCille.es               } 
    {                                                       } 
    {          a 2017 Juan C.Cilleruelo initiative          } 
    {                                                       } 
    {*******************************************************} 
    
    unit Buttons;
    
    {$S-,W-,R-} 
    {$C PRELOAD}
    
    interface
    
    uses Windows, Messages, Classes, Controls, Forms, Graphics, StdCtrls, 
         ExtCtrls, CommCtrl;

It does not matter if you place a type section before a const section, or if you mix type and const sections up in any order you choose.

The implementation should list the word implementation first, then the uses clause, then any include statements or other directives:

    implementation

    uses Consts, SysUtils, ActnList, ImgList;

    {$R BUTTONS.RES}


### 2.2.3 uses declarations
Inside units, a uses declaration should begin with the word **uses**, in lowercase. Add the names of the units (following the capitalization conventions used in the declaration found inside the units):

    uses MyUnit;

Each unit must be separated from its neighbor by a comma and a space character, and the last unit should have a semicolon after it:

   uses
      Windows, SysUtils, Classes, Graphics, Controls, Forms, TypInfo;

It is correct to start the uses clause on the next line, as in the previous example, or you may start the list of units on the same line:

    uses Windows, SysUtils, Classes, Graphics, Controls, Forms, TypInfo;

   (To be written: The order and format of the unit clause. (first System, after data, etc...)

### 2.2.4 class/interface declarations
A class declaration begins with two spaces, followed by an identifier prefaced by a capital T. Identifiers should begin with a capital letter, and should have capital letters for each embedded word (InfixCaps). Never use tab characters in your Object Pascal source. Example:

    TMyClass

Follow the identifier with a space, then an equals sign, then the word class, all in lower case:

    TMyClass = class

If you want to specify the ancestor for a class, add a parenthesis, the name of the ancestor class, and closing parenthesis:

    TMyClass = class(TObject)
   
Scoping directives should be two spaces in from the margin, with the same identation as the class itself and declared in the order shown in this example:

    TMyClass = class(TObject) 
    private
    protected
    public
    published 
    end;
     
    (To be written: cases in that we can duplicate sections, 

Data should always be declared only in the private section, and its identifier should be prefaced by an F. All type declarations should be four spaces in from the margin, this is, 2 more than the class itself:

    TMyClass = class(TObject) private
      FMyData: Integer;
      function GetData: Integer; procedure SetData(Value: Integer);
    public 
    published
      property MyData: Integer read GetData write SetData; 
    end;

Interfaces follow the same rules as class declarations, except you should omit any scoping directives or private data, and should use the word interface rather than class.


# 3 Naming Conventions
Except for **reserved words and directives**, which **are in all lowercase**, all Pascal identifiers should use InfixCaps, which means the first letter should be a capital, and any embedded words in an identifier should be in caps, as well as any acronym that is embedded:

    MyIdentifier MyFTPClass

The major exception to this rule is in the case of header translations, which should always follow the conventions used in the header. For instance, write **WM_LBUTTONDOWN**, not **w m_ L B u t t o n D o w n **.

Except in header translations, **do not use underscores to separate words**. Class names should be nouns or noun phrases. Interface or class names depend on the salient purpose of the interface.

GOOD type names:

    AddressForm, ArrayIndexOutOfBoundsException

BAD type names:

    ManageLayout // verb phrase delphi_is_new_to_me // underscores

## 3.1 Unit Naming
Use InfixCaps, as described at the beginning of this section. See also the section on unit declarations

## 3.2 Class/Interface Naming
Use InfixCaps, as described at the beginning of this section. Begin each type declaration with a capital T:
See also the section on class/interface declarations.

## 3.3 Field Naming
Use InfixCaps, as described at the beginning of this section. **Begin each type declaration with a capital F, and declare all data types in the private section, using properties or getters and setters to provide public access.** 
For example, use the name GetSomething to name a function returning an internal field value and use SetSomething to name a procedure setting that value.
**Do not use all caps for const declarations** except where required in header translations.
We discourage the use of Hungarian notation:

CORRECT

    FMyString: string;

INCORRECT

    lpstrMyString: string;

The exception to the Hungarian notation rule is in enumerated types.

    TBitBtnKind = (bkCustom, bkOK, bkCancel, bkHelp, bkYes, bkNo, bkClose, bkAbort, bkRetry, bkIgnore, bkAll);

In this case the letters bk are inserted before each element of this enumeration. bk stands for But t onKind.

When thinking about naming conventions, consider that **one-character field names should be avoided except for temporary and looping variables.**

Avoid variable l ("el") because it is hard to distinguish it from 1 ("one") on some printers and displays.

## 3.4 Method Naming
Method names should use the InfixCaps style. Start with a capital letter, and capitalize the first letter of any subsequent word in the name, as well as any letters that are part of an acronym. All other characters in the name are lower case. **Do not use underscores to separate words**. Note that this is identical to the naming convention for non-constant fields; however it should always be easy to distinguish the two from context. **Method names should be imperative verbs or verb phrases**.
Examples:

    // GOOD method names:
    ShowStatus, DrawCircle, AddLayoutComponent

    // BAD method names:
    MouseButton          // noun phrase; doesn't describe function 
    drawCircle           // starts with lower-case letter 
    add_layout_component // underscores

    // The function of this method is unclear. Does
    // it start the server running (better: StartServer), 
    // or test whether or not it is running
    // (better: IsServerRunning)?
    ServerRunning // verb phrase, but not imperative

A method to get or set some property of the class should be called GetProperty or SetProperty respectively, where Property is the name of the property.

Examples:

    GetHeight, SetHeight

A method to test some boolean property of the class should be called IsVisible, where Visible is the name of the property.

Examples:

    IsResizable, IsVisible

## 3.5 Local Variable Naming
Local variables follow the same naming rules as field names, except you omit the initial F, since this is not a Field of an object. (see section 3.3).

## 3.6 Reserved Words
Reserved words and directives **should be all lowercase**. This can be a bit confusing at times. For instance types such as Integer are just identifiers, and appear with a first cap. Strings, however, are declared with the reserved word string, which should be all lowercase.

## 3.7 Type Declarations
All type declarations should begin with the letter T, and should follow the same capitalization specification laid out in the beginning of this section, or in the section on class declarations.

#4 White Space Usage

##4.1 Blank Lines
Blank lines can improve readability by grouping sections of the code that are logically related. A blank line should also be used in the following places:
After the copyright block comment, package declaration, and import section. Between class declarations.
Between method declarations.
4.2 Blank Spaces
Object Pascal is a very clean, easy to read language. In general, you don't need to add a lot of spaces in your code to break up lines. The next few sections give you some guidelines to follow when placing spaces in your code.
4.2.2 Blanks should not be used:
Between a method name and its opening parenthesis. Before or after a .(dot) operator.
Between a unary operator and its operand.
Between a cast and the expression being cast.
After an opening parenthesis or before a closing parenthesis.
After an opening square bracket [ or before a closing square bracket ]. Before a semicolon.
Examples of correct usage:
function TMyClass.MyFunc(var Value: Integer); MyPointer := @MyRecord;
MyClass := TMyClass(MyPointer);
MyInteger := MyIntegerArray[5];
                    Examples of incorrect usage:

function TMyClass.MyFunc( var Value: Integer ) ; MyPointer := @ MyRecord;
MyClass := TMyClass ( MyPointer ) ;
MyInteger := MyIntegerArray [ 5 ] ;
