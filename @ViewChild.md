# @Viewchild()

ViewChild decorator can be used to select elements in the template of the component, and make them available in the component class. ( **Basically its a substitute of template reference variable** )

ViewChild therefore is a decorator that helps us find child elements in that component view. so in that components template.


To do that ViewChild needs a selector as an argument; see blow;

It will find the Button Component in the template of this component. And make available in the .ts file.

`@Viewchild(ButtonComponent) form; //Either pass a Component or a template variable`

`@ViewChild('form') form: ElementRef<HTMLFormElement>; // don't pass any CSS Selector`