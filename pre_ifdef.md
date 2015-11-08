Checks if given define is existing requires an `#endif` to end it everything between the `#ifdef <DEFINE>` and the `#endif` will either be added to the end code or not depending on if the define was found or not. it is possible to add an #else to it so that there is an alternative.

##### Examples:

```
#ifdef FOOBAR
...
#endif

#ifdef SOMETHING
...
#else
...
#endif
```