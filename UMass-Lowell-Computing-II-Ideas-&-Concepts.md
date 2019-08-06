Welcome to the UML-C-Practice-Code wiki!
# General Note:
> This wiki and repo will not contain any homework, test, or project code from the Computing II class as that would break the academic dishonesty policy. This site is however a place to store main ideas and concepts that are discussed and will contain some code relating to separate projects that I do on my own time. 
### A quick statement about these projects:
> While there may be algorithms used from the class discussed here, none of them will relate to graded material. Everything you see here will discuss topics that you can already find online. Copying of code from these examples will be fairly obvious and most likely will not workout without a decent amount of work on your part. This site will be a good way to get accustomed to key ideas and concepts for incoming students or for anyone studying Data Structures and Algorithms in C.

***

## Project One that I have included on this repo is a Bank Account system.
For the most part it is a remake of a program I did for my previous course in Java minus read/write and some other functionality. The main algorithms that are used in this project rely on using a vector data type (dynamic array of 0-n elements). The key ideas I focussed on were sorting and searching. The program goes allows the creation of multiple accounts that are handled via pointers. One account creation, we pass the vector's address to the function,

```c
access = create(&account_array);      
```
This then calls an insertion method with the list and new account,
insertion() will automatically grow to size*2 when the capacity is reached, dynamically allocating memory,
```c
void insertion(struct List * arr, Account value) {
  if(arr -> index >= arr -> size) {
    Account * newArray = (Account*)malloc(arr->size * 2);
    arr->size = arr->size * 2;
    for(int i=0; i<arr->index; i++) {
      newArray[i] = arr->arr[i];
    }
    arr->index++;
    newArray[arr->index] = value;
    arr->arr = newArray;
    //puts("freed array");
    free(newArray);
  } else {
    arr->index++;
    arr->arr[arr->index] = value;
  }
}
```
After that, we use an insertion sort algorithm to ensure accounts are in sorted order,
```c
void sort(struct List * arr) {
  for(int i=1; i<arr->index; i++) {
    for(int j=i; j>=0 && arr->arr[j-1].accNum > arr->arr[j].accNum; j--) {
      Account temp = arr->arr[j];
      arr->arr[j] = arr->arr[j-1];
      arr->arr[j-1] = temp;
    }
  }
}
```
The way the insertion sort algorithm works is,
```c
while the previous element, [j-1] is greater than [j], 
we want to swap [j-1] with [j]
until [j-1] < [j], in which case we increment the max index, i, by one.
This algorithm sorts the vector by taking an element from i and moving it downwards into the correct location.
```
When a user requests their account, they must follow a login procedure which includes an account number, username, and password. Due to the inevitability of laziness, this will probably forever be the case, however if one wanted to, they could use a hash table to associate a key generated from a username + password to access the account object rather than using a vector and binary search which is surely slower although may take up less space depending on the amount of accounts stored.
Since the user provides a randomly generated account number, one can apply an easy Binary Search (as opposed to doing comparisons alphabetically). The method I used was a recursive binary search algorithm,
```c
Account* binarySearch(struct List * arr, int l, int r, int targetNum) {
  if(r >= l) {
    int mid = l + (r-l)/2;

    if(arr->arr[mid].accNum == targetNum) {
      Account* point = &(arr->arr[mid]);
      return point;
    }
    if(arr->arr[mid].accNum > targetNum)
      return binarySearch(arr, l, mid-1, targetNum);
    return binarySearch(arr, mid+1, r, targetNum);
  }
  
  return NULL;
}
```
This function will return NULL if the account is not found as a base case if r < l.