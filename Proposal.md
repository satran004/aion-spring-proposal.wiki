## Overview
This project plans to provide native spring framework support for smart contract calls on Aion blockchain.

To invoke a method of a smart contract deployed on Aion block chain, application developer only has to 
 * define an interface with few annotations
 * provide connection properties

The applications built using Spring framework can take advantage of this library. This library will abstract all the complexity of creating connection and invoking aion java api / type conversions.

This will help non-blockchain developers to easily integrate smart contract calls inside their application. 
 
The project will provide a jar library which can be included to any standard spring based java applications. (maven, gradle etc.)

## How to use this library ? 

The goal is to provide a very simple integration point. All heavy lifting of actual interaction with the blockchain will be done in the library code. This will leverage on spring framework's feature like DI, dynamic proxy.

1. Create a java interface for the smart contract that you want to invoke. 

2. All methods which need to be invoked from application has to be declared in this interface. The method signatures should be same as the actual solidity contract's method signatures. 
The type of the method arguments and return types should be according to solidity->java type mapping (will be documented later).  

3. Annotate the contract java interface with required annotations. It should also support more than return parameters.

```
@Contract(address="contract_address")
public interface Address {

     @ContractMethod
     public String addAddress(String name, String address);

     @ContractMethod 
     public List<String> names();

     @ContractMethod(solidityName="get_address")
     public String getAddress(String name);
    
     @ContractMethod
     public User getUser(Strig name); //For multiple return types
 }
```
```
@ContractMethodReturn
class User {
   @Index(0)
   String name;

   @Index(1) 
   String address;
}
```

3. Developer must be able to inject a contract interface in standard way to any other java class.
```
@Autowired
Address  address;
```

To invoke contract method:
```
address.addAddress("xyz", "sample address")
```

4. For additional supports (like contract deployment, setting nrgLimit, nrgPrice etc), the contract interface can  extend a "BaseContract" interface which will be provided by the library.

So above contract interface can be written as

```
@Contract(address="contract_address")
@ContractSource("classpath://Address.sol")  //Optional. Only required, if contract deployment is supported.
@ContractSource("classpath://Address.abi")  //Optional. Only required, if contract has already been deployed.
public interface Address extends BaseContract {

     @ContractMethod
     public String addAddress(String name, String address);

     @ContractMethod 
     public List<String> names();
     ...
 }
```
The "BaseContract" method which will be provided by the library will have similar definition.
```
interface BaseContract {

   public DeployReponse deploy(...)

   //Can be used by the application to directly access Aion apis. For advanced developers only.
   public IAionApi getConnection(...) 
}
```
5. The aion blockchain connection specific properties will be provided in application.yml file or passed to the application in other supported ways.

Example:
```
aion.rpc.endpoint = tcp://[host]:[port]
max_pool_size=[number]
```

To deploy the contract in another java class, 
```
address.deploy();
```

# Implementation

During application initialization, the library do the followings:  

1. All contract specific annotations are processed.
2. The implementation class are created dynamically using byte code generation library like cglib.
3. The generated implementation classes will be using Aion Java Api to interact with the blockchain.
4. The library maintains a connection pool.
5. A spring boot start will be provided for easier configuration.

**Note:** Exact definition of annotations and configuration parameters may change during implementation.



 
