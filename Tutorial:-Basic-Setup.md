The _**String**_ "128" has to be converted to an _**Integer**_.

To perform the processing, an implementation of the _**Processor**_ extension _com.mantledillusion.data.saman.interfaces.**Converter**_ is implemented as follows:

```java
public class StringToIntegerConverter implements Converter<String, Integer> {
    
    Integer toTarget(String source, ProcessingDelegate context) throws NumberFormatException {
        return Integer.parseInt(source);
    }
}
```

Now an instance of that implementation is integrated into the _**Processor**_ set of a _**ProcessorRegistry**_:

```java
ProcessorRegistry registry = ProcessorRegistry.of(new StringToIntegerConverter());
DefaultProcessingService mappingService = new DefaultProcessingService(registry);
```

That _**DefaultProcessingService**_ instance can now the used as a generic mapping service:
```java
Integer i = mappingService.process("128", Integer.class);
```

As you can see, it is hidden which _**Processor**_ actually performs the processing. 

Of course, String to Integer conversion is trivial, but it only serves as an example.