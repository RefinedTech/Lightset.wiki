After loading some data, we want to fetch it! Here are your options to do so
```java
each(BiConsumer<String, Object>) : Iterate over all the keys and their values

getRaw(String, Object)          : Get a key's value, if it does not exist, use default, returns an Optional<Object>
getNullableRaw(String, Objedct) : equal to getRaw(String, Object), however it returns an Object

getRaw(String)         : Get a key's value, if it does not exist, an empty Optional is returned
getNullableRaw(String) : Get a key's value, if it does not exist, null is returned

get(String, T)         : Get a key's value, if it does not exist, use default, returns an Optional<T>
getNullable(String, T) : Get a key's value, if it does not exist, use default, returns an instance of T

<T>get(String)         : Get a key's value, if it does not exist, returns an empty Optional
<T>getNullable(String) : Get a key's value, if it does not exist, returns null
```

Example
```java
// Loads a config
Lightset lightset = Lightset.resource("myconfig.env");
lightset.get("myproperty")
    .ifPresent(System.out::println);
```