# Alternative to ngOnDestroy

`private destroyRef = inject(DestroyRef);`

while calling:


`this.destroyRef.onDestroy( ()=> {`
    `clearInterval(interval);`
 `}`