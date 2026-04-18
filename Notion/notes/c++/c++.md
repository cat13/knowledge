- ==the usage of "using" keywo====r====d==
    - using a namespace
        
        ```C++
        using namespace com.facebook
        ```
        
    - define alias
        
        ```C++
        using my_myface = com.facebook.RealtimeImpl;
        my_myface f1{};
        ```
        
    - define function alias
        
        ```C++
        using my_func = int (*)(size_t size); //using alias_name = return-type(*)(argument list)
        ```
        
    - define partial or full instanced a template.
        
        ```C++
        template<typename T, typename F>
        struct NarrowCaster const {
         T cast(F value){
           const auto converted = static_cast<T>(value);
           const auto backwards = static_cast<F>(converted);
          if(value != backwards) throw std::runtime_error("narrow");
          return converted;
         }
        }
        
        //************ define partial instanced template.
        template<typename F>
        using short_caster = NarrowCaster<short, F>;
        
        .....
        
        const short_caster<int> caster; //*** using short_caster defined previously.
        ```
        

- [[#Basic]]
    - [[#why we want to so many different type of constructors]]
    - [[#standard data type cheetsheet]]
        - [[#Sequence container]]
        - [[#Associative containers]]
    - [[#String]]
- [[#standard lib c++17]]

# Basic

## why we want to so many different type of constructors

The classes user might want to chose they constructor? copy is safe so won’t change original object, using move will make performance better but risk the original instance. so the caller choose type of constructor by pick the right type of parameters. lvalue parameter is saying using copy constructor. rvalue parameter is saying using move constructor.

## standard data type cheetsheet

- Optional
- Pair
- Tupple

### Sequence container

- std:array <array> analogy to native array.
- std:vector <vector> continue memory allocation.
    
    vector is resize-able, keep in mind if original capacity not enough. new memory allocated and all elements copy to new memory.
    
- Deque fast in and fast out
    
    internal memory model no necessary be sequence. so size... operation might not best.
    
- List <list> not sequence memory, is doubly linked list.
- Stacks stack's memory model depends undeline data structure. programmer could choice using vector, array or list as underline storage model
- Queue <queue>
- priority queue <queue> this is the heap in leetcode point of view. so it's priority_queue
- bitsets <bitset>

  

### Associative containers

- Set <set> memory model usually is red-black tree.
- Multisets <set> multiset might not that useful, it allow add same elements multiple times.
- unordered_set <unordered_set> memory model is hash table.
- map <map> red-black tree for key.

  

## String

- std::string
    
    this is a vector like class, mutable so it might less efficient
    
- std::string_view <string_view> this is not mutable reference of std::string
    
    ```Bash
    std::string str("hello world")
    std::string_view view(str);
    ```
    
- regular expression <regex>

  

# standard lib c++17

- check type of class
    
    ```C++
    \#include <type_traits>
    cout << std::is_integeral<int>::value // <int> is class not instance.
    ```
    
      
    

  

[[Boost]]