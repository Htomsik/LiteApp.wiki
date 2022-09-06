_**Stores is keep information and notify when it changes.**_

### Diagram

![](https://raw.githubusercontent.com/Htomsik/LiteApp/master/Structures/Store/Store.png)


In yours realizations Store can have more than one some different notifiers.

Example:
- Notify when value is null or default.
- Notify when value is same as custom parameters.

It depends on your imagination and needs.

> I think, later i will add Stores with notifiers that were you seen in example.



### Simple store realization example

<details>
  <summary>Store example</summary>

     public interface IStore
      {
   
        object? CurrentValue { get; set; } 

        //  Notify when value changed  
        event Action? CurrentValueChangedNotifier;  
    }

    // Simple relalization of IStore
    public class SimpleStore : IStore
    {

        private object? _currentValue;
    
        public object? CurrentValue
        {
            get => _currentValue;
            set
            {
                _currentValue = value;
                CurrentValueChangedNotifier?.Invoke();
            }
        }

        public event Action? CurrentValueChangedNotifier;
    }

    //example in Wpf app when store getting from outer sources (ex: IOC container/ other class etc)
    Public class example
    {
        private readonly IStore _simpleStore;
        
        //Getting information from store
        public object SomeInformation => _simpleStore.CurrentValue;
            
        public example(IStore simpleStore)
        {
            _simpleStore = simplestore;
            
            //When value changing notifier retranslating in INPC
            _sinpleStore.CurrentValueChangedNotifier += () => OnPropertyChanged(nameof(SomeInformation)); 
        }
    }

</details>