- [[#Important concepts]]
- [[#Syntax]]
    - [[#Basic]]
    - [[#Keywords]]
    - [[#Template ]]
    - [[#Method @L_method]]
    - [[#OOP]]
    - [[#Advanced topic]]
    - [[#Function ]]
        - [[#fold expression]]
    - [[#Operators ]]
    - [[#Refresh (study again and again)]]
- [[#Functional programming]]
- [[#common lib]]
- [[#String]]
- [[#Template]]
    - [[#function template design principle]]

# Important concepts

  

- Match
    
    an activities always need looking for best match. call method, using operation, assign value. thats why we have so many different difinitions.
    
    ```C++
    int a = 0;
    double d{1.0}
    doSomething(a); void doSomething(int something) is best match
    doSomething(d); void doSomething(double d) is best match.
    
    class MyClass{
    	MyClass operator+(int other){...};
    	MyClass Operator+(double other){...};
    }
    
    MyClass my_val{};
    my_val + a; //match MyClass operator+(int other){...};
    my_val + d; //m atch MyClass Operator+(double other){...};
    ```
    
- why do std::move?
    
    move just do cast to rvalue. but why? the reason is make the casted result **match** certain thing. parameter type of a method... say if a class has constructor which accept rvalue parameter then it will be called.
    

  

# Syntax

## Basic

- [[L_Reference_Point]]
    
    ### Point
    
    - Define Point
        
        ```C++
        int* mypoint
        ```
        
    - get value/instance referenced by point
        
        ```C++
        *mypoint = 12;
        int a = *mypoint;
        ```
        
    - access member of instance from point
        
        ```C++
        *mypoint->callme();
        *mypoint->age = 12;
        ```
        
    - Array and point
        
        ```C++
        //array and point share some common properties.
        int arr[]{1,2,3};
        int* arr_point = arr;
        
        //access element of array
        arr[1] = 10;
        *(arr + 1) = 10;
        ```
        
    - what is decay regarding point vs array
        
        convert array to point will lost some properties of array like length. **for(int i : array) is ok** but **for(int i : *array_point) is no good.**
        
    - miscellaneous
        
        ```JavaScript
        //void point
        void* void_point; //can't dereference *void_point is invalid
        
        nullptr; //point to nothing if(nullptr) return false
        ```
        
    
    ### reference
    
    - define reference
        
        ```JavaScript
        int val{12};
        int& val_ref = val;
        cout << val_ref << endl; //output is 12;
        ```
        
    - reference vs point
        - reference must initialize at the time define
        - reference can’t point to null
        - reference is const by nature. it can’t be change after initizlized.
    
- type aliasing
    
    ```C++
    using My_Str = const char[250];
    using Color = ABC::DEF::Color;
    My_Str words{"always"};
    ```
    
- if statement with initialize
    
    ```C++
    if(i = 0; i < 10){
    ...
    }
    ```
    

## Keywords

- volatile
    
    prevent compile optimize. if I have 2 volatile variables in scope, the order of accessing those 2 variables will not be changed by compile.
    
    this could be used in parameter declare
    
    ```C++
    int my_fun(volatile int& x);
    ```
    

  

## Template

- class template [[L_template_generic]] 
    
    ```C++
    template<typename T, typename U>
    class MyClass{
    	X foo(const U& input) const{
    		....
    	}
    }
    ```
    
- function/method template
    
    not typename template parameter is allowed. but it has to be not temporary value.
    
    ```C++
    template<typename T, typename U, int Z>
    T do_something(const U& input){};
    ```
    
- template with name binding
- template with function type
- template with another template
- template metaprogramming

## Method @L_method

- define a method accept const parameter and won’t change instance
    
    ```C++
    //2nd const indicate this method won't change the instance this method
    //associated with.
    void behavior_good(const MyClass& parameter) const; 
    ```
    

## OOP

- [[L_Class]] 
    
    ```C++
    class ClassName{
    	public:
    		void hello();
    	  String world();
      private:
       ....
    }
    ```
    
- [[L_Constructor]] 
    
    ```C++
    Class ClassName{
    	private:
    		size_t _age;
      public:
    		//regular constructor
    		ClassName(const size_t age):_age{age}{};
    	  //or
    		ClassName(const size_t age){
    			_age = age;
    		}
    		
    		//copy constructor
    		ClassName(const ClassName& other);
    
    		//copy assignment
    		ClassName& operator=(const ClassName& other);
    
    		//move constructor
    		ClassName(ClassName&& other);
    
    		//move assignment
    		ClassName& operator=(ClassName&& other);
    }
    ```
    
- [[L_create_instance]] 
    
    ```C++
    //single instance
    int a = 0;
    int a{}; //prefered
    int a = {};
    int d; 
    //array
    int arr[]{1,2,3};
    int arr[3]{};
    int arr[3]{1,2,3};
    int arr[3]; //the elements are not initialized.
    ```
    
- [[L_Destructor]] 
    
    ```C++
    class ClassName{
    	...
    	~ClassName(){
    		...
    	}
    }
    //make sure interface define virtual decostructor.
    ```
    
- Default constructor and disable default Constructor
    
    ```C++
    class ClassName{
    	...
    	public:
    		ClassName(parameters...) = default;
    		~ClassName() = default;
    }
    //disalbe default impl
    class ClassName{
    	...
    	ClassName(parameters...) = delete;
    	~ClassName() = delete;
    }
    ```
    
- Interface [[L_Interface]] 
    
    ```C++
    //class having virtual method only is interface.
    class MyInterface{
    	virtual void doSomething(const String& str);
    	 //has to define in interface, otherwise subclass might not call deconstructor
    
    	virtual ~MyInterface() = default;
    }
    ```
    
- Inheritance [[L_Inheritance]] 
    
    ```C++
    class MyInterface{
    	virtual void doSomething(...);
    }
    
    class MyImpl : MyInterface{
    	void doSomething(...) override{
    }
    }
    ```
    

## Advanced topic

- Lifecycle of object [[L_instance_lifecycle]]
    
    - what time a new instance might created? may or may not.
        - pass instance to a method, parameter
        - when I call new something
        - when I using initialize statement like MyClass m{};
        - return instance from method call
        - using assign = to assign instance to another variable.
    
      
    

## Function

- declare a function
    
    ```C++
    [prefix] [returntype] method_name(parameters...) suffix -> type_expression{}
    ```
    
- Suffix modifier
    - noexcept
    - const
    - final
    - override
    - volatile
- Prefix modifiers
    - virtual
    - constexpr
    - [[noreturn]] and other attributes
    - inline could be replace by constexpr I believe.

### fold expression

```C++
template <typename... T>
constexpr auto sum(T... args){
	return (... operator args);
}
```

- equals to
    
    ```C++
    //assme there are  parameters
    (... operator args) equals to (((E1 op E2) op E3) op E4) op E5
    (args op ...) equals to E1 op (E2 op (E3 op (E4 op E5)))
    ```
    

## Operators [[L_Operators]]

- comma operator
    
    ```C++
    //evalute multiple expressions and return last expression
    expression_1, expression_2, expression_3
    ```
    
- operator override. new is overridable 
    
    ```C++
    class MyClass{
    	...
    	MyClass operator+(AnotherClass other) const{}
    ```
    
- type convert operator
    
    ```C++
    class MyClass{
    	operator target_type() //const{
    	}
    //operator int() const{};
    ```
    
- prevent implicit conversions
    
    ```C++
    class MyClass{
    	explicit operator int() const {}
    }
    
    //MyClass will not be able to convert int implicit.
    ```
    

  

## Refresh (study again and again)

Effective c++ item 1

Effective c++ item 19

  

# Functional programming

# common lib

# String

The language don’t allow using string literal to initial an instance of class that expected std::string.

A a = “string”; will be decay to char*[] instead of string.

  

# Template

## function template design principle

pass parameter by value instead of parameter

- Copying is not possible.
- Parameters are used to return data.
- Templates just forward the parameters to somewhere else by keeping all the properties of the original arguments.
- There are significant performance improvements.