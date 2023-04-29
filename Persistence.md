The app allows you to persist your songs/artists using XML, JSON, or YAML.

XML is used by default, but you can change which one is used by switching the commented line in `Main.kt`:

```kotlin
private val songAPI = SongAPI(XMLSerializer(File("songs.xml")))
//private val songAPI = SongAPI(JSONSerializer(File("songs.json")))
//private val songAPI = SongAPI(YAMLSerializer(File("songs.yaml")))
```

## Dependencies

These are the Maven dependencies that handle persistence for each data format:

- XML - [XStream](https://x-stream.github.io/) (using [DomDriver](https://x-stream.github.io/javadoc/com/thoughtworks/xstream/io/xml/DomDriver.html))
- JSON - XStream (using [JettisonMappedXmlDriver](https://x-stream.github.io/javadoc/com/thoughtworks/xstream/io/json/JettisonMappedXmlDriver.html))
- YAML - [Jackson](https://github.com/FasterXML/jackson) (using [YAMLMapper](http://fasterxml.github.io/jackson-dataformat-yaml/javadoc/2.7/com/fasterxml/jackson/dataformat/yaml/YAMLMapper.html))

Since the only thing being stored is an `ArrayList` of songs/artists, the files usually turn out pretty simple

## See also

For instructions on how to load your songs/artists from a file, see the wiki section on [_"Load Songs or Artists from File"_](https://github.com/piotrpdev/songs-app/wiki/Load-Songs-or-Artists-from-File)

For instructions on how to save your songs/artists to a file, see the wiki section on [_"Save Songs or Artists to File"_](https://github.com/piotrpdev/songs-app/wiki/Save-Songs-or-Artists-to-File)