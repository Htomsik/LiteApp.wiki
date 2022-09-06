_**Parametrize services differ from defalut service by working with parameter**_

### Current parametrize services in package

> Data is actual on v0.0.7 

<details>
  <summary>Current services interfaces</summary>

- IParamNavigationService: <- Navigate something with Generic parameter
  - methods :
    - void Navigate(TValue parameter)


- IFullParamNavigationService: IParamNavigationService + ICloseService based
  - methods :
    - void Navigate(TValue parameter)
    - void close()

    

</details>