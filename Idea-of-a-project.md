## **Main idea is separation MVVM projects on re-used units:**

### [Stores]()

  _**Stores is keep information and notify when it changes.**_

### [Services]()

_**Services is processing information or manage it in stores.**_

They are usually do 1-2 operations and user* doesn't know how service work. He only see interactions methods.

> user - is a abstraction of something that use service

### [Repositories]()

_**Repositories is a advanced stores that have more processing methods than in services**_

> In current version (0.0.7) repositories doesn't support, but i'm sure that i adding it soon.

