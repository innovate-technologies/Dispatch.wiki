Templates are re-usable units. They contain an `*` in their name which then is used to have a unique name. For example `cast-*.service` can become `cast-leo.service` and `cast-maartje.service`. When this happend it will *copy* the content of the template over to a unit. If the template changes the units created from it will remain the same. 

## How to understand this as a non technical person?
![Two identical papers with different names](https://static.eyskens.me/stolen-homework-gh.png)

*Just imagine a gopher has copied your homework and only changed their name*
