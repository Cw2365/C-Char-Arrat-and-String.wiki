question 1.how do i increase the length of an array? i got a pointer to it.





konwledge 1.the difference between strlen() and sizeof().
sizeof() get the array size of all space, however strlen() only get the amount of space we use and don't contain '\0'.


knowledge 2.the methods and considerations for initializing arrays
* we can represent this with a comma-separated list.But this method can only be used during initialization.
* we can't use one array header to assign values to another array.However,we can use its members to individually assign values to the members of another array.
* the value of array header can't be changed,but we can use it to represent some values.

konwledge 3.the difference between string array and string pointer.
a string array is a copy of a string from memory.so it has two stores.and string array copy can be change.However,string pointer directly use the data in memory.So its modification causes errors.so we're going to add const in front of string pointer.