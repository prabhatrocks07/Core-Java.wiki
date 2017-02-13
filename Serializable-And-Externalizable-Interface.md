## Serialization

To serialize an object means to convert its state to a byte stream so that the byte stream can be reverted back into a copy of the object. A Java object is serializable if its class or any of its superclasses implements either the java.io.Serializable interface or its subinterface, java.io.Externalizable. Deserialization is the process of converting the serialized form of an object back into a copy of the object.

### Serialization in Java

* Serialization in java is a mechanism of writing the state of an object into a byte stream.

* It is mainly used in Hibernate, RMI, JPA, EJB and JMS technologies.

* The reverse operation of serialization is called deserialization.

* It is mainly used to travel object's state on the network (known as marshaling).


### java.io.Serializable interface

* Serializable is a marker interface (has no data member and method).

* The Cloneable, Runnable and Remote are also marker interfaces.

### Java Serialization with Inheritance (IS-A Relationship)

* If a class implements serializable then all its sub classes will also be serializable.

### Java Serialization with Aggregation (HAS-A Relationship)

* If a class has a reference of another class, all the references must be Serializable otherwise serialization process will not be performed. In such case, NotSerializableException is thrown at runtime.

* All the objects within an object must be Serializable.

### Java Serialization with static data member

* If there is any static data member in a class, it will not be serialized because static is the part of class not object.

### Java Transient Keyword

* If you don't want to serialize any data member of a class, you can mark it as transient.

### Java Serialization with array or collection

** Rule:** In case of array or collection, all the objects of array or collection must be serializable. If any object is not serialiizable, serialization will be failed.


## Externalizable in java

* The Externalizable interface provides the facility of writing the state of an object into a byte stream in compress format. It is not a marker interface.

* The Externalizable interface provides two methods:

    * **public void writeExternal(ObjectOutput out) throws IOException**
    * **public void readExternal(ObjectInput in) throws IOException**