# Signal: viewchild()

Below is the implementation of **viewchild()** signal which is just a replacement of **@ViewChild()** decorator.

`private form = viewchild<ElementRef<HTMLFormElement>>('form');`

calling..

`this.form()?.nativelement.reset();`


If it all you want to remove the '**?**' in the above, then you should call signal with **required **as below:


`private form = viewchild.required<ElementRef<HTMLFormElement>>('form');`


calling..

`this.form().nativelement.reset();`
