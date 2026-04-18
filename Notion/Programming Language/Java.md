- [[#Advanced concept]]
    - [[#generic ]]
        - [[#]]

# Advanced concept

## generic [[L_template_generic]]

- collection generic
    
    ```C++
    //the concept could be out/read and in/put
    //a collection should be either read only or write only 
    case 1 I need a collection read data from only then this 
    List<? extends String> container;
    String val = container.get(0);//safe always.
    
    case 2 I need collection write to
    List<? super String> container;
    so List<Object> realcontainer is safe because I can
    realcontainer.add("hello");
    ```