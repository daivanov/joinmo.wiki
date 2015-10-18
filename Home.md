# Use cases:

## Object instantiation

```java
final PodamFactory factory = new PodamFactoryImpl();
MyObject myObject = factory.manufacturePojo(MyObject.class);
```

## Object instantiation with generic types

```java
final PodamFactory factory = new PodamFactoryImpl();
MyObject<String, Integer> myObject
        = factory.manufacturePojo(MyObject.class, String.class, Integer.class);
```

## Object instantiation, which requires a factory

```java
final PodamFactory factory = new PodamFactoryImpl();
final RandomDataProviderStrategy strategy
        = (RandomDataProviderStrategy) factory.getStrategy();
strategy.addFactory(MyObject.class, MyObjectFactory.class);
MyObject myObject = factory.manufacturePojo(MyObject.class);
```

## Object instantiation, which requires a static factory

```java
final PodamFactory factory = new PodamFactoryImpl();
final RandomDataProviderStrategy strategy
        = (RandomDataProviderStrategy) factory.getStrategy();
strategy.addFactory(MyObject.class, PowerMockito.class);
MyObject myObject = factory.manufacturePojo(MyObject.class);
```