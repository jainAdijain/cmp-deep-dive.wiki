# Constructor vs ngOnInit()

* You should prefer **ngOnInit()** for initialization work.
* It is considered a good practice in angular applications to keep your constructor lean and only do basic class initialization work in there.
* **Difference** - In **ngOnInit()** angular is done initializing the component inputs. So if your component receives any input values, those values will be initialized and will be available in this hook.