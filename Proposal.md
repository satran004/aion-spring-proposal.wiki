## Goal
This project plans to provide native spring framework support for smart contract calls on Aion blockchain. So the application can interact with solidity contracts through a standard POJO.

The high level steps or tasks are :
 * Developer will copy Abi file to java project's main/resources/abi folder.  (Mutlitple abi files must be supported)
 * A Maven plugin will generate a Java interface from the abi definitions with all required annotations. 
 * The maven code generation process will also generate equivalent junit test code (skeletons).
 * Optionally, developer can also manually create/edit an equivalent interface with required annotations. 
 * Developer will provide connection properties in the config file.
 * Explore the possibility of creating a Spring boot starter (Optional).

The applications built using Spring framework can take advantage of this library. This library will abstract all the complexities of creating connection and invoking aion java api / type conversions.

This will help non-blockchain developers to easily integrate smart contract calls inside their application. 
 
The project will provide a jar library which can be included to any standard spring based java applications. (maven, gradle etc.)

## How to use this library ?  - Usage Specification

The goal is to provide a very simple integration point. All heavy lifting of actual interaction with the blockchain will be done in the library code. This will leverage on Spring Framework's feature like DI, dynamic proxy generation.

The following steps needs to be done by the developer or library user for integration >

1. Copy abi file to main/resource/abi folder of a maven java project.

2. Maven plugin will generate a Java interface with all the method definitions same as Smart contract.The method signatures must be same as the actual solidity contract's method signatures. 
The type of the method arguments and return types will be according to solidity->java type mapping.

3. To listen to contract events, user has to define a method with a pre-defined signature.   

3. The code generation process will annotate the contract java interface with the required annotations. Methods must also support more than one return parameters as required by the solidity contract.

4. The maven code generation process will also generate equivalent unit test cases (skeleton code) for all the generated methods in the interface.

```
@Contract(address="contract_address")
@ContractSource("classpath:Address.abi")
public interface Address {

     @ContractMethod
     public Response addAddress(String name, String address);

     @ContractMethod(constant = true)  //Read method
     public List<String> names();

     @ContractMethod(solidityName="get_address", constant= true)
     public String getAddress(String name);
    
     @ContractMethod
     public User getUser(Strig name); //For multiple return parameters

     @ContractEvent(names= ["eventName"], filter="{}")
     public Publisher listenAddressUpdateEvent();
 }
```
```
@ContractMethodReturn
interface User {
   @Index(0)
   String name;

   @Index(1) 
   @encoding("hex") //Optional 
   String address;
}
```

3. Developer must be able to inject a contract interface in the standard spring way to any other java class.
```
@Autowired
Address  address;
```

To invoke contract method:
```
address.addAddress("user1", "sample address")
```

4. For additional supports (like contract deployment, unlock account, setting nrgLimit, nrgPrice etc), the generated contract interface will  extend a "BaseContract" interface which will be provided by the library.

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

## Implementation

During application initialization, the library must do the followings:  

1. All contract specific annotations are processed.
2. The implementation classes are generated dynamically using byte code generation library like cglib.
3. The generated implementation classes will be using Aion Java Api to interact with the blockchain.
4. The library maintains the connection pool.
5. A spring boot starter will be provided for easier configuration.

**Note:** Exact definition of annotations and configuration parameters may change during implementation.



 
