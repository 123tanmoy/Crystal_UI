# Java Script
## Varibale
## Data Type
## Operator
## Conditional Statement (if else)
## Loop (for, while)
## Array
## class
## function/method

# Variable
> Varibale is used to store the value

In JS we have 3 ways of declare a variable by using below keywords
1. `var`
2. `let`
3. `const`

> `Keyword` is special key/word/syntax which is defined by the programing language to do some special operation.

### Declare a variable
#### var
```
var name='Rohan' // string data
var address="Hyderabad" // string data
var pincode=500081
var dob=1990-01-15
var age=35 // whole number
var gender='Male'
var marks=85.6 // fractional number
var eligibleForVote=true
```
> `var` : use to declare a varibale
>
> `varibaleName` : the name of the variable which can store into computer memory for future operations or its identification if the data in memory
>
> `=` : this is use to assign right hand side value to left hand side 
>
> `'Rohan' or 500081` : these are the value

#### let
`let` keyword is same as `var` keyword, means to declare a variable either we can use `var` or `let`.
`ex. let age=35;`

> The core difference between `var` and `let` is:
> 
> `var` is a global scope where as `let` is a local scope


## Data Type
Every value we will store into a varibale that contains a format, that format is called Data Type
1. `string` : contains the text data (alpha numeric). The string data can ne indentified by single quote (') or double quote (")
2. `number` : If you want to store any data between 0-9 this data called numberic type. Numeric type will directly without any quote. Number type devided into 2 types
    1. Whole number - 10,200,5000 etc
    2. Fractional number - 10.5,200.56 etc
3. `Boolean` : If we want to store the value in TRUE/FALSE format, then we have to use Boolean type

> JS is not a `type saftey` language
> Type saftey means there is no restriction to assign the value to the varibale, no matter which type of data you want to store

#### Compare C with JAVA SCRIPT
```
C lang
int age=35; // OK
int marks='Rohan' // WRONG
string name=35 // WRONG
float marks=85.6
marks=90.6 // OK
marks='ABCD' // WRONG
type varibaleName=value;

Here based on the type the value will assign

JS Lang
var age=35; // OK
var marks='Rohan' // OK
var userName='Koiwsik01'
Here based on the value type will assign
var age=35 // number
age='Rohan' // OK // string
above declaration is allow in JS
```