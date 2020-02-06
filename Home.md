# Welcome to the Darktheft wiki!

# Iterating over Enum Values in Java

##  1.Overview
```
Enum in Java is a datatype that helps us assign a predefined set of constants to a variable.

In this quick article, we'll see different ways in which we can iterate over an Enum in Java.
```

## 2. Iterating Over Enum Values
Let's first define an Enum, so that we can create some simple code examples:
```
public enum DaysOfWeekEnum {
    SUNDAY,
    MONDAY,
    TUESDAY, 
    WEDNESDAY, 
    THURSDAY, 
    FRIDAY, 
    SATURDAY
}
```
Enums do not have methods for iteration like forEach() or iterator(). Instead, we can use the array of the Enum values returned by the values() method.

## 2.1. Iterate Using for Loop
Firstly, we can simply use the old-school for loop:
```
for (DaysOfWeekEnum day : DaysOfWeekEnum.values()) { 
    System.out.println(day); 
}
```
 ## Darktheft 
## darktheft
