## `class tannus.core.Page` ##
> The core Page-Controller Class.  It's not enormously useful un-extended, and is meant primarily as a parent-class
> of any/all Page-Controllers in a given application.

###### [*View Source*](https://github.com/DavisDevelopment/tannus/blob/master/tannus/core/Page.hx) ######
###### *[[About Pages | Pages]]* ######

---

### Instance Fields ###

##### `var route : Route` #####
> The route that instantiated `this` class  

##### `var parameters : Map<String, String>` #####
> A Map of all parameters defined by `route`

##### `var title : Ptr<String>` #####
> A Pointer to the window title

##### `var hash : Ptr<String>` #####
> A Pointer to the URL's [hash property](https://developer.mozilla.org/en-US/docs/Web/API/URLUtils.hash)
