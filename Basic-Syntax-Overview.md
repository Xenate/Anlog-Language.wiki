Let us take a look at some syntax. 

Anlog tries to avoid using variables and declaring types are used as an alternative. To define a type we use the keyword "type", then we define the identifier which starts with a lowercase letter and can contain then contain either uppercase letters or lowercase letters. This is then followed by a sort, an arrow if you desire another sort afterwards and so on. The built in sorts include, int, int64, int32, int16, byte, string, symbol, boolean, float, float64, float32, float16, float8, list, seq, array, o,  and unit. We can define a type like this:
``` prolog
type name int -> byte -> symbol -> o
```
This is left associative so it is equivalent to:
``` prolog
type name (((int) -> byte) -> symbol) -> o
```
If this does not work for you then you can bend it to your will the parenthesis method seen in the previous example. Next we should look into kinds. kinds are like sorts but less specific and more easily definable then we should use kind. To define a kind we use the following syntax:
``` prolog
kinds pair type -> type -> type
```
The type we have just defined is a pair of values so we could use it in a type declaration like so:
``` prolog
type name int -> pair int string -> list int -> o
```
Next we should take a look at sorts, then afterwards we will look at how we can use these and what o means. To define a sort we use the following syntax:
``` prolog
sort identifier
    ~
    ~
    ~
```
When I use these tilda's I am specifically referring to where you put things. Sorts allow us to define properties of something hence creating a data type. For example if we wanted to define the natural number, we would define all nine peano axioms and then we could use the type as a type for natural numbers.

Now lets look at use for these.
Lets define a type:
``` prolog
type hasAge string -> int16 -> o
type canDrink string -> o
```
Now we can define some people. If there is any confusion, o just means that it is a predicate.
``` prolog
hasAge "Jeanne" 22
hasAge "Clarence" 29
hasAge "Ellaheh" 19
hasAge "Morty" 19
```
Now we can create a predicate:
``` prolog
canDrink Someone :- hasAge Someone Age, Age >= 21
```
This is a predicate that takes in a string (a token starting with a capital inside a type is a variable) and asks if that same string is affiliated with a person who has an age greater than or equal to 21. Now if we wanted to query to see who can drink we use the following code:
``` prolog
canDrink Someone
```
This will return all all people declared in hasAge with an age greater than or equal to 21. If we wanted to more specific to ask if a person can drink we can say:
``` prolog
canDrink "Jeanne"
```
This will return a boolean. In this case, it will return true. But what if we had two Jeanne's with different ages? To solve this we use the requirement that types on either side be congruent (equivalent with different identifiers). Because of this we will create the predicate:
``` prolog
type hasAge string -> int16 -> o
type canDrink string -> int16 -> o

canDrink Someone Age :- hasAge Someone Age, Age >= 21
```
If we want to query this we can use the following code:
``` prolog
canDrink Someone Age
```
This will return everybody that can drink, this will return everybody that can drink with a given name:
``` prolog
canDrink "Jeanne" Age
```
And this will return everybody who can drink with a given Age:
``` prolog
canDrink Someone 22
```

Moving forward, there are things that we cannot do with this predicate but we can do with similar predicates. For example, suppose we wanted to see if an age is technically viable to be true regardless of if anybody has that age. If we wanted to do this we need to use the option type in our type declaration. Lets look back at the types we designed:
```prolog
type hasAge option string -> int16 -> o
type canDrink option string -> int16 -> o
```
This allows us to define a predicate that can include the first parameter but it is not required. If we wanted to create a new predicate we can write this:
``` prolog
canDrink Someone Age :- hasAge Someone Age, Age >= 21
```
In this example Someone is optional so we can query this:
``` prolog
canDrink 34
```
This query will return true because 34 is above 21 regardless of if anybody has an age of 34.

Undoubtedly, one of the coolest features in Anlog is reversibility. Some of you may have realized that for many predicates the process can be reversed. If we create the following type and predicate:
``` prolog
type pair int -> int -> o
type swapped int -> int -> o

swapped A B :- pair B A
```
This allows us to give a pair of int64' and reverse their placement. If we want to query we can do like this:
``` prolog
swapped 12 13
```
This will return 13 and 12 as a pair that we define earlier. One thing you may notice though, is that if we enter 13 12 we get the original pair that we entered. But in some examples this does not work for example if used the following code:
``` prolog
type triple int64 -> int64 -> int64 -> o
type swapped int64 -> int64 -> int64 -> o

swapped A B C :- triple C A B
```
in this example if we query swapped 1 2 3 we get 3 1 2 but if we perform the operation on 3 1 2 we get 2 3 1 instead of 1 2 3. We get just perform the operation once more but this is an inefficient process for larger and more computationally intensive predicates, so we reverse the predicate. Using the previous predicate we can now query its reverse with the following syntax:
``` prolog
reverse swapped 3 1 2
```
This will return the triple 1 2 3. It is in the best interests of the programmer to try and design the software in a way that produces many reverses and few new calculations because the compiler stores the original data so reversing is simply the request to memory. There are some exceptions mainly being if you are reversing something that has not been computed. We will get into software architecture rules later.

