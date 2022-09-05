# Main Idea: 
_**Stores is keep information and notify when it changes.**_

# Realization

## Diagram
![](https://raw.githubusercontent.com/Htomsik/LiteApp/master/Structures/Store/Store.png)

## Simple store realization example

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