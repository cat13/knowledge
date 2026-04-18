- [[#Syntax]]
- [[#common lib]]
    - [[#String]]
    - [[#List container]]

# resources

[language study in chinese](https://practice-zh.course.rs/elegant-code-base.html)

# Syntax

- Function [[L_method]] 
    
    ```Rust
    //using snake name lower_case_name
    fn name_method(pa1:u32, pa2:i32)-> i32{}
    
    //function return nothing not expression
    fn do_nothing() -> (){...}
    ```
    
- variable [[L_variable]] [[L_Reference_Point]] 
    
    ```Rust
    let a = 42; // a is variable and immutable.
    a = 15;//WRONG can't do
    let a = a + 1; //OK, I claim a NEW variable named a which shadow old one.
    let a = String::from("hello"); //OK, shadow old a with new one with new type.
    {
    	let a = 15; //OK a is new variable named a shadow out scope a. it's 15
    }
    //a is string again because the inside scopde shadow don't affect outside.
    
    let mut b = 48; //mutable
    let ar = &a; //create reference of a
    let x = b + *ar; //dereference ar.
    
    //Mutable references have one big restriction: 
    //you can have only one mutable reference to a 
    //particular piece of data at a time. 
    //This code that attempts to create two mutable references to s will fail:
    //this is WRONG
    {
    	let mut s = String::from("hello");
    
        let r1 = &mut s;
        let r2 = &mut s; //WRONT
    }
    ```
    
- loop flow control
    
    ```Rust
    //loop is expression.
    
    //using lable in loop
    fn main() {
        let mut count = 0;
        'counting_up: loop { //a lable created
            println!("count = {}", count);
            let mut remaining = 10;
    
            loop {
                println!("remaining = {}", remaining);
                if remaining == 9 {
                    break;
                }
                if count == 2 {
                    break 'counting_up; // break to label location.
                }
                remaining -= 1;
            }
    
            count += 1;
        }
        println!("End count = {}", count);
    }
    
    fn main() {
        let mut counter = 0;
    
        let result = loop {
            counter += 1;
    
            if counter == 10 {
                break counter * 2; //return from loop
            }
        };
    
        println!("The result is {}", result);
    }
    ```
    
- match
    
    ```Rust
    match target {
    	pattern(extract_variable) => result_expression // I can use extracted variable here
    	pattern2(_) => expression // I don't care extract variable
      pattern3 => expression // no variable in this pattern
    	_ => default expression // match all
    }
    
    //if let shortcut
        let config_max = Some(3u8);
        match config_max {
            Some(max) => println!("The maximum is configured to be {}", max),
    				// valid_name => someing //valid_name is wildcard match
            _ => (),
        }
    
    
    //equals to 
    fn main() {
        let config_max = Some(3u8);
    //Some(max) is only match I care about. 
        if let Some(max) = config_max { //
            println!("The maximum is configured to be {}", max);
        }else{
    		}
    }
    ```
    

  

# common lib

## String

- immutable string
    
    ```Rust
    std::str 
    ```
    
- mutable string
    
    String
    

## List container

- immutable continue container
    
    ```Rust
    array
    let a1 = [1,2,3];
    let a2 = [0;3]; // [0,0,0];
    ```
    
- mutable continue container
    
    vector