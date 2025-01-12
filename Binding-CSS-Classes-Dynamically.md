# Binding CSS Classes Dynamically

## Single Class

`[class.status]="condition"`

## Multiple class

`<div [class]= "{`
     `key: value,`
     `key: value`
     `}">`

key represents css class and value represents the condition on which the class is applied.
So remember the name of the property which is a css class should have a condition.

For Eg: lets suppose the CSS class name is .status-online {} 

How this can be added in the template as : 

    `<div [class]="{`
       `status: true,`
       `status-online: currentStatus === 'online'   // wrong`
    `}">`

In above case, it will display a runtime error, though IDE will not display an error, because property name cannot be added in this way, instead, you
have convert these properties into String. This is allowed by both JS and TS.

    `<div [class]="{`
       `status: true,`
       `'status-online': currentStatus === 'online'   // right`
      `}">`

