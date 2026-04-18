# [c4 model website](https://c4model.com/)


# 4 level abstractions
## software system
- a software system made up of multiple containers
- hard to give a abstraction of software system. 
- could be a application, product, service. or a team owned product.
## container
a container contain multiple components, container could be, container is essentially a runtime boundary around some code that is being executed or some data that is being stored.
- server-side web app
- client-side web app
- client-side desktop application
- mobile app
- server-side console application, cli
- serverless function
- database
- blob or content store, (s3)
- file system
- shell script
## component
component implemented by multiple code. a group of **related functionality** encapsulated behind a well-defined interface. Components are NOT separately deployable units. container is. In language like java, a component is collection of java implementations,  an interface.
- a web controller
- a kafka listener
## code
