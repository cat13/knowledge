- [[#Important concepts]]
- [[#Syntax]]
    - [[#Basic]]
    - [[#Keywords]]
    - [[#Template ]]
    - [[#Advanced topic]]
- [[#OOP]]
- [[#Functional programming]]
    - [[#Lambda]]
- [[#Idioms]]
    - [[#Collections]]
- [[#String ]]

# Important concepts

  

  

  

# Syntax

## Basic

- for loop? //for xx in xxx

- set properties of an instance with obj. setH objt.setJ all the time
    
    ```Kotlin
    val myRec = Rantagle()
    myRec.apply{
    	lenght = 4
    	height = 12
    }
    //OR
    val myRec = Rectangle().apply{
    	length = 4
    	height = 12
    }
    ```
    
- java 7 try with resource
    
    ```Kotlin
    val stream = Files.newInputStream(Paths.get("/some/file.txt"))
    stream.buffered().reader().use { reader ->
        println(reader.readText())
    }
    ```
    

## Keywords

- val // immuatable variable
- var //mutable variable
- **lateinit** //a properties no necessary init at constuct time. using property_name.isInitialized to check if it had been initialized.
- const //const is not val, it’s compile time constance. const val s = “hello” is legit
- when expression //which means it produce value
    
    ```Kotlin
    when(obj){
    	1 -> "One"
    	"Hello" -> "greeting" //object no necessary be same type.
    	anything could evulate to bool "in, is..." -> "result"
    	else -> "Unknown"
    }
    ```
    

## Template

  

## Advanced topic

# OOP

- Define a new class [[L_Constructor]] [[L_Class]]
    
    Using default parameter and named parameter over multiple constructors.
    
    define data class which automatically generate tostring equals and hashcode
    
    **data class User**
    
    ### call super class constructor
    
    ```Kotlin
    //call super class constructor
    open class user(val nickName: String){....}
    class TwitterUser(nickname: String): User(nickName){}
    ```
    
    ### inline class. using inline class if the raw type not safe to use. inline is safer and cheap
    
    ```Kotlin
    @JvmInline
    value class UsdCent(val amount: Int) //only one parameter allowed
    
    fun tax(cost: UsdCent): Int = cost.amount * 6
    
    println("${tax(UsdCent(12))}")
    ```
    
    ### factory methods and static methods
    
    companion objects or put method definition in a file without wrap inside a class.
    
    ### anonymous class.
    
    ```Kotlin
    interface User....
    val instance = object : User{imple here}
    ```
    
    ### singletons class
    
    ```Kotlin
    object User{
    	//no constructor allowed
    	//the instance created immediately at the point of fefinition.
    }
    ```
    
    ### by key word, fast way create a wrapper class
    
    by keyword allow create a wrapper class over inner class then adding extra methods and properties to it.
    
    ```Kotlin
    class DelegatingColltion<T>(innerList:Collection<T> = ArrayList<T>()):Collection<T> by inner
    ```
    
    ### prevent other call constructor
    
    ```Kotlin
    class User private constructor(val nickName: String){...}
    ```
    
    ```Kotlin
    //constructor can be ignore if no annotation or visibility modifies
    //this is class def with primary constructor
    class MyClass constructor(var field1:Int, val field2:SomeClass){...}
    
    class MyClass(var field:Int){
    	val firstName: String,
    	val lastName: String,
    	init { //multiple init blockes allowed
    		//this will be executed during constructore.
    		println...
    		firstname = "hello"
    	}
    }
    
    //2ndary constructor. make sure call primary first.
    class Person(val name: String) {
        val children: MutableList<Person> = mutableListOf()
        constructor(name: String, parent: Person) : this(name) {
            parent.children.add(this)
        }
    }
    
    //override
    interface Shape {
        val vertexCount: Int
    }
    
    class Rectangle(override val vertexCount: Int = 4) : Shape // Always has 4 vertices
    
    class Polygon : Shape {
        override var vertexCount: Int = 0  // Can be set to any number later
    }
    
    ```
    

## [[L_Interface]]

abstract and implemented method allowed, no field allowed

```Kotlin
interface MyInterface {
fun bar()
fun foo() {
      // optional body
    }
}

//implement
class Sub : MyInterface {
	override fun bar()...
	oveerride fun foo
}
```

- functional interface SAM. an interface with only one method
    
    ```Kotlin
    fun interface KRunnable {
    	fun invoke()
    }
    ```
    

## [[L_Inheritance]]

```Kotlin
open class Parent...

class SubClass : Parent ...
```

- abstract class and create instance of abstract class
    
    ```Kotlin
    abstract class MyAbstract{
    	abstract fun doSomeThing();
    }
    
    val myImpl_1 = object : MyAbstract{
    	override fun doSomeThing()....
    }
    ```
    
- declare properties [[L_OOP_properties]] !!! the properties just name, it’s not actual memory hold the value, system generate implicit backing field for it which could be access with “field” keyword.
    
    ```Kotlin
    !!! the properties just name, 
    
    class Address {
        var name: String = "Holmes, Sherlock"
        var street: String = "Baker"
        var city: String = "London"
        var state: String? = null
        var zip: String = "123456"
    }
    //OR
    in primary constructor.
    ```
    
- Getter and Setter
    
    ```Kotlin
    var stringRepresentation: String
        get() = this.toString()
        set(value) {
            setDataFromString(value) // parses the string and assigns values to other properties
        }
    ```
    
- change the implicit backing filed 
    
    ```Kotlin
    privatevar _table: Map<String, Int>? =nullpublicval table: Map<String, Int>
    get() {
    if (_table ==null) {
                _table = HashMap() // Type parameters are inferred
            }
    return _table ?:throw AssertionError("Set to null by another thread")
        }
    ```
    
- what if interfaces’s impl name conflict?
    1. need provide implement with same name to overwrite
    2. can call super method with superclass<InterfaceName>.methd(…()

- if statement could be expression → it can produce value
- extension function, adding a extra function to an object? fun String.myAddFun()...

- Access out class’s super class
    
    ```Kotlin
    open class Rectangle {
        open fun draw() { println("Drawing a rectangle") }
        val borderColor: String get() = "black"
    }
    
    class FilledRectangle: Rectangle() {
        override fun draw() {
            val filler = Filler()
            filler.drawAndFill()
        }
    
        inner class Filler {
            fun fill() { println("Filling") }
            fun drawAndFill() {
    						//!!!!!!!!!!!!!!!
                super@FilledRectangle.draw() // Calls Rectangle's implementation of draw()
                fill()
                println("Drawn a filled rectangle with color ${super@FilledRectangle.borderColor}") // Uses Rectangle's implementation of borderColor's get()
            }
        }
    }
    
    fun main() {
        val fr = FilledRectangle()
            fr.draw()
    }
    ```
    

## Function [[L_method]]

- Define a method function
    
    ```Kotlin
    fun fun_name(para1: Int para2: Double = 1.0) : Int{} // para2 has default value. 
    fun fun_name(para1: Int) : Int? {} //the result is nullable
    ```
    
- Function return nothing
    
    fun something():Unit{...}
    
- single line function defination
    
    fun something(parameters...) : Int = 1 + 2; //:int could ignore
    
- extension function/add method to class defined by others
    
    extension function is nothing but static method with first parameter is the target instance.
    
      
    
    ```Kotlin
    //file name MyString.kt
    fun classname.<method_name>(parameters...):<return_value>{}
    //fun String.lastChar():Char = this.get(this.length - 1_
    //in java this is char MyStringKt.lastChar(String target)
    ```
    
    - variation extension properties
        
        ```Kotlin
        val String.lastChar : Char
        	get() = get(length - 1)
        ```
        
- varargs
    
    ```Kotlin
    fun <T> listOf<T>(vararg values: T): List<T> {...}
    ```
    
- infix function Infix call is the method allow place method name between the target object name and the parameter. 1.to(”other”) <> 1 to “other”
    
      
    
      
    
- define function inside another function which is allowed

## Operators [[L_Operators]]

- is operator , no necessary do case if “is” succes
    
    ```Kotlin
    if(obj is String){
    	obj.length //length is a string method //no necessary case
    }
    
    //change visibility or ijnect only 
    var setterVisibility: String = "abc"
        private set // the setter is private and has the default implementation
    
    var setterWithAnnotation: Any? = null
        @Inject set // annotate the setter with Inject
    ```
    

  

# Functional programming

## Lambda

- Always in curly braces {x:Int, y: Int → x * y}
- assign lambda to a variable is allowed. val l = {x: Int, y:Int → x * y}
- direct call lamba
    - run { println(42)}
    - { println(42)}()

- using **with** to target instance for many methods
    
    ```Kotlin
    fun alphabet():String{
    	val sb = StringBuilder()
    	return with(sb){
    		for(leter in 'A'..'Z'){
    	append(letter)
    	append("\now")
    	toString()
    }
    ```
    
- using **apply** as **with.** only difference is **“apply”** return pass in intance

# Idioms

## Collections

- traverse map 
    
    ```Kotlin
    for((k,v) in map){
    	println("$k -> $v")
    }
    ```
    
- Initialize collection
    
    ```Kotlin
    val list = listOf("a", "b", "c")
    val map = mapOf("a" to 1, "b" to 2}
    ```
    

# String

- String template
    
    ```Kotlin
    var a = 1
    val s1 = "a is $a"
    //expression allowed "${expression}"
    val s2 = "${s1.replace("is", "was")}, but now is $a"
    ```
    
- multiple using tripple quote 
    
    ```Kotlin
    val multipleLine = """
    line 1
    line 2
    line 3
    """
    ```
    

  

### Null related

- execute if NOT null
    
    ```Kotlin
    val something
    
    ...
    
    something?.let {
    ...
    }
    ```
    
- execute if null
    
    ```Kotlin
    val something
    ....
    val result = something("email") ?: throw IllegaStatement
    
    //if not null else candy
    something?.size ?: "empty"
    ```
    

### Cull multiple methods on an object instance

  

```Kotlin
class Turtle {
	fun penDown()
	fun penUp()
}

val t = Turtle()

with(t){
	penDown()
	penUp()
}
```