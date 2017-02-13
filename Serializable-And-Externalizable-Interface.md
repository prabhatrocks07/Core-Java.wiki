## Serialization

To serialize an object means to convert its state to a byte stream so that the byte stream can be reverted back into a copy of the object. A Java object is serializable if its class or any of its superclasses implements either the java.io.Serializable interface or its subinterface, java.io.Externalizable. Deserialization is the process of converting the serialized form of an object back into a copy of the object.

### Serialization in Java

* Serialization in java is a mechanism of writing the state of an object into a byte stream.

* It is mainly used in Hibernate, RMI, JPA, EJB and JMS technologies.

* The reverse operation of serialization is called deserialization.

* It is mainly used to travel object's state on the network (known as marshaling).

