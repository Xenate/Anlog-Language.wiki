Let us take a look at some syntax. 

Anlog tries to avoid using variables and declaring types are used as an alternative. To define a type we use the keyword "type", then we define the identifier which starts with a lowercase letter and can contain then contain either uppercase letters or lowercase letters. This is then followed by a sort, an arrow if you desire another sort afterwards and so on. The built in sorts include, int, int64, int32, byte, string, symbol, boolean, float, float64, float32, float8, list, seq, array, o,  and unit. We can define a type like this:
```
type name int -> byte -> symbol -> o
```
This is left associative so it is equivalent to:
```
type name (((int) -> byte) -> symbol) -> o
```
If this does not work for you then you can bend it to your will the parenthesis method seen in the previous example. Next we should look into kinds. kinds are like sorts but less specific and more easily definable then we should use kind. To define a kind we use the following syntax:
```
kinds pair type -> type -> type
```
The type we have just defined is a pair of values so we could use it in a type declaration like so:
```
type name int -> pair int string -> list int -> o
```
Next we should take a look at sorts, then afterwards we will look at how we can use these and what o means. To define a sort we use the following syntax:
```
sort identifier
    ~
    ~
    ~
```
When I use these tilda's I am specifically referring to where you put things. Sorts allow us to define properties of something hence creating a data type. For example if we wanted to define the natural number, we would define all nine peano axioms and then we could use the type as a type for natural numbers.

Now lets look at use for these.
Lets define a type:
```
type hasAge string -> int -> o
```