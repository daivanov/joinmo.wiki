# Use cases:

## Object instantiation

    final PodamFactory factory = new PodamFactoryImpl();
    MyObject myObject = factory.manufacturePojo(MyObject.class);

## Object instantiation with generic types

    final PodamFactory factory = new PodamFactoryImpl();
    MyObject<String, Integer> myObject
            = factory.manufacturePojo(MyObject.class, String.class, Integer.class);

## Object instantiation, which requires a factory

    final PodamFactory factory = new PodamFactoryImpl();
    final RandomDataProviderStrategy strategy
            = (RandomDataProviderStrategy) factory.getStrategy();
    strategy.addFactory(MyObject.class, MyObjectFactory.class);
    MyObject myObject = factory.manufacturePojo(MyObject.class);

## Object instantiation, which requires a static factory

    final PodamFactory factory = new PodamFactoryImpl();
    final RandomDataProviderStrategy strategy
            = (RandomDataProviderStrategy) factory.getStrategy();
    strategy.addFactory(MyObject.class, PowerMockito.class);
    MyObject myObject = factory.manufacturePojo(MyObject.class);