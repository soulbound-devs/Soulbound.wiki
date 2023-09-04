# Register Methods

Register methods are methods where the `IRegistrationContext`s that an extension specifies are passed into in order to register them. Only use this context to register the things that are supposed to be registered in that method.

# Can Register

Can register methods are used during registration to query whether to register something. This is affected by priority. If any extension returns false, the object will not be registered. It is highly recommended not to override this.

# On Register

On register methods are called after registering something but before moving on to the next object.

# On Registration Done

On registration done methods are called after all objects of a certain type have been registered but before their registries are made immutable.

# On Modify (ONLY IN 1.7.0-ALPHA AND LATER)

Here is the recommended location for modifying and removing things. While modifying can be accomplished by modify methods and removing by can register and unregister methods, those may not work correctly depending on the priority of an extension. Here, all objects are already present in the registry and you can therefore safely modify the registries. Adding to registries here should never be done.

# On Registered

The `onRegistered` method is called immediately after an extension has been registered.

# Get Context Types

Get context types methods are used to get the context type(s) you want to use for registering, in case you added custom ones. These methods return the names of your context separated by `, `. By default, this returns "default" for all cases. Having multiple contexts will call register methods multiple times, so make sure to check for that in your register methods!
