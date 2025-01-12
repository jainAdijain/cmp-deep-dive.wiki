# Targeting the Host element

Every Component element has Host element.

for Eg: A component with a selector of `app-header` targets an `<app-header>` element which is rendered into the real DOM.

The elements targeted by your component selectors do **NOT** act as placeholder and are **NOT** replaced when the page is rendered!
Instead the selected elements are preserved and simply **"enhanced"/taken** over by your component logic & markup!

## Programmatic Access to host element

Use Case - You might need to interact your host element inside your TS code.

`constructor(private el: ElementRef);`

**OR**

`private el = inject(ElementRef);`

ElementRef - is a class defined by Angular which defines a reference to some element that's rendered to the page.