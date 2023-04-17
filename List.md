## List datatype
List can store multiple datatypes at the same time.

Lists are of mutable types only.

We have various list attributes whose syntax is:
1. Declaration: 
> var variable <- [1,2,"hello"];
2. len: returns length of list:
> variable <- list_name.len;
3. push: to push an element at end of list:
> list_name.push variable;
> list_name.push element;
4. pop: to pop an element at particular index:
> list_name.pop index;
5. insert: to insert an element at particular index:
> list_name.insert value index;
6. index: to get first encounter of given variable
> variable <- list_name.index element;
7. count: count the number of encounters of  the given element
> variable <- list_name.count element;
8. at: To get the value at given index
> variable <- list_name.at index;
9. update: to update the value at provided index
>  list_name.update element index;

Example:
[images/list.png]