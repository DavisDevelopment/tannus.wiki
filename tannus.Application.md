

## `class tannus.Application` ##
> This class is used for [[multi-page code-delegation|Multi-Page-Code-Delegation]], via it's `route` method.

---
### Instance Methods ###

##### `function route(url : String, ?handler : Dynamic, ?pageClass : Class<Page>)` #####
> @param url - a [[route description |Route-Descriptions]] in the form of a string  
> @param handler - a function to run when the created route is activated, if provided  
> @param pageClass - a custom [[page | tannus.core.Page]] class to use for the page(s) as described by `url`

