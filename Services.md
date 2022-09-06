_**Services is process some information. Usually working with stores.**_

### Diagram

![](https://raw.githubusercontent.com/Htomsik/LiteApp/master/Structures/Service/Service.png)

In yours realizations Services can be re-used with switchable store.

> Later i will add some realizations in packet with switchable store.


### Simple service realization example

<details>
  <summary>Services example</summary>
    
    //Something close service
    Public interface ICloseService
    {
        void Close();
    }

    //Simple close services that deleted value in store.
    public class SimpleStoreCloseServices
    {
        private readonly IStore _simpleStore;

        public SimpleStoreCloseServices(IStore simpleStore)
        {
            _simpleStore = simpleStore;
        }

        public void Close() => _simpleStore.CurrentValue = null;
    }

</details>

### Current services in package:

> Data is actual on v0.0.7 

<details>
  <summary>Current services interfaces</summary>

- ICloseService: <- Close something
  - methods :
    - void close() 


- INavigationService: <- Navigate something
  - methods :
    - void Navigate() 


- IFullNavigationService: INavigationService + ICloseService based
  - methods :
    - void Navigate() 
    - void close() 


- IParamNavigationService: <- Navigate something with Generic parameter
  - methods :
    - void Navigate(TValue parameter)


- IFullParamNavigationService: IParamNavigationService + ICloseService based
  - methods :
    - void Navigate(TValue parameter)
    - void close()

    

</details>
