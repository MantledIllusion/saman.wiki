The following Pojos might be given:
```java
public class PojoA {
    
    public String aString;
    public PojoC pojoC;
}

public class PojoB {
    
    public String bString;
    public PojoC pojoC;
}

public class PojoC {
    
    public String cString;
}
```

By using the ProcessingService instance given to Processors for processing, a Processors can be implemented separately for each type without knowing each other:

```java
public class AtoOtherAConverter implements Converter<PojoA, PojoOtherA> {
    
    PojoOtherA toTarget(PojoA source, ProcessingDelegate context) {
        PojoOtherA target = new PojoOtherA();
        target.setAString(source.aString);
        target.setPojoC(context.process(source.pojoC, PojoOtherC.class));
        return target;
    }
}

public class BtoOtherBConverter implements Converter<PojoB, PojoOtherB> {
    
    PojoOtherB toTarget(PojoB source, ProcessingDelegate context) {
        PojoOtherB target = new PojoOtherB();
        target.setBString(source.bString);
        target.setPojoC(context.process(source.pojoC, PojoOtherC.class));
        return target;
    }
}

public class CtoOtherCConverter implements Converter<PojoC, PojoOtherC> {
    
    PojoOtherC toTarget(PojoC source, ProcessingDelegate context) {
        PojoOtherC target = new PojoOtherC();
        target.setCString(source.cString);
        return target;
    }
}
```

As you can see, _**CtoOtherCConverter**_ will be reused by both _**AtoOtherAConverter**_ and _**BtoOtherBConverter**_ without those converters even knowing.