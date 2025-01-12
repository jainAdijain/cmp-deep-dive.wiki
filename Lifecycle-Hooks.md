# ngDoCheck()

Related to change detection mechanism. Invoked by Angular, whenever Angular thinks that a UI update might be needed. So whenever it it detects any event or anything anywhere in the entire application, not just in a particular component but anywhere across the app, that could lead to data changes. So this hook is invoked a lot.