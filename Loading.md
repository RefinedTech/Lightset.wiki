The first course of action is to load the library, you can use the following methods

```java
load(InputStream) : Loads from an input stream
load(Path)        : Creates an input stream for that path and loads it
load(File)        : Creates an input stream for that file and loads it
load(String)      : Creates a Path and calls load(Path)

resource(String) : Grabs a resource, creates an input stream and loads it
resource(File)   : Grabs the path for the file, creates an input stream and loads it (from the resources folder)
resource(Path)   : Grabs a resource from the path, creates an input stream and loads it (relative to the resources folder)

connection(URLConnection) : Gets the input stream from the collection and reads it

url(URL)    : Opens a connection to the URL and calls connection(URLConnection)
url(String) : Creates an URL and calls url(URL)

string(CharSequence) : Creates a ByteArrayInputStream and calls load(InputStream)
```

Most commonly you'll use `load(File)` or `resource(String)`

Example

```java
// Loads a config from the resources folder
Lightset lightset = Lightset.resource("myconfig.env");
```