# Disabling the styles in Components by unlocking through ViewEncapsulation

`encapsulation: ViewEncapsulation.emulated; //Default Setting`

1. **emulated** means that angular emulates the shadow DOM behavior which is the browser thing, which in the end means the styles belong to the component or an element should be scoped to that Style.

2. The shadow DOM is not a TS or angular specific feature instead its a browser feature because in the browser you can also build custom HTML elements totally without angular.

3. And angular emulates that browser feature for its own components.

in order to disable that style encapsulation we use `NONE`

By Default, Component styles are scoped to the Component to which they belong.


**Shadow DOM**
Its a browser feature that allows you to attach hidden DOM structures to DOM elements.
For eg: The built-in <video> element hides a more complex DOM tree that's used internally.

For CSS styling, the Shadow DOM can be used to scope CSS styles to that hidden tree - instead of applying styles globally to the entire page.

Angular can **emulate** this Shadow DOM browser feature for its own component.