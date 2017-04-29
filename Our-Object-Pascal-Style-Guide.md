# Object Pascal Style Guide

**Abstract:** This article documents our style for formatting Delphi code. It is based on the original document developed by the Delphi team, and published by Charles Calvert, but include our peculiar vision on some sections. This document don't pretend to be an academic vision, only shall to be the vision of the team develping scAccounting in senCille.es

## Object Pascal Style Guide

We don't want to force you to change your conventions, but we insist that all code that ships with scAccounting products follows these conventions. We strongly encourage you to follow these conventions when submitting code into any form of public repository.

Object Pascal is a beautifully designed language. One of its great virtues is its readability. These standards are designed to enhance that readability of Object Pascal code. When developers follow the simple conventions laid out in this guide, they will be promoting standards that benefit all Delphi developers by using a uniform style that is easy to read. Efforts to enforce these standards will increase the value of a developer's source code, particularly during maintenance and debugging cycles.

It goes without saying that these are conventions based primarily on matters of taste. Though we believe in, and admire the style promoted in these pages, we support them not necessarily because we believe they are right and others are wrong, but because we believe in the efficacy of having a standard which most developers follow. The human mind adapts to standards, and finds ways to quickly recognize familiar patterns, thereby assimilating meaning quickly and effortlessly. It is the desire to create a standard that will make reading code as simple as possible for the largest number of people that is behind this effort. If at first our guidelines seem strange to you, we ask you to try them for awhile, and then we are sure you will grow used to them over time. 

Before closing this introduction, I want to reiterate that on all source code related to scAccounting, these standards are the law. We want to present our code in a unified and easy to read style, and enforcing the rules in this guide is the simplest way to achieve that end.


## 1.0 Introduction
This document is not an attempt to define a grammar for the Object Pascal language. For instance, it is illegal to place a semicolon before an else statement; the compiler simply won't let you do it. As a result, I do not lay that rule out in this style guide. This document is meant to define the proper course of action in places where the language gives you a choice. I usually remain mute on matters that can only be handled one way.

### 1.1 Background
The guidelines presented here are based on the public portions of the scAccounting source. The scAccounting source should follow these guidelines precisely. If you find cases where the source varies from these guidelines, then these guidelines, and not the errant source code, should be considered your standard. Nevertheless, you should use the source as a supplement to these guidelines, at least so far as it can help you get a general feel for how your code should look.

## 2.0 Source Files
This paper only treats the formatting of DPR and PAS files.

### 2.1 Source-File Naming
If you are appending several words to create a single name, then it is best to use capital letters for each word in the name: MyFile.pas. This is known as **InfixCaps**, or **Camel Caps**. Extensions should be in lower case.

### 2.2 Source-File Organization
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

