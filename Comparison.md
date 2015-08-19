# Gmock vs EasyMock

## Basic Usages

### EasyMock

```java
List mock = createMock(List.class);

expect(mock.get(0)).andReturn("one");
expect(mock.get(1)).andStubReturn("two");
mock.clear();
expectLastCall().andThrow(new RuntimeException());

replay(mock);

someCodeThatInteractsWithMock(mock);

verify(mock);
```

### Gmock

```java
def mock = mock(List)

mock.get(0).returns('one')
mock.get(1).returns('two').stub()
mock.clear().raises(RuntimeException)

play {
  someCodeThatInteractsWithMock(mock)
}
```

Or even shorter:

```java
def mock = mock(List) {
  get(0).returns('one')
  get(1).returns('two').stub()
  clear().raises(RuntimeException)
}

play {
  someCodeThatInteractsWithMock(mock)
}
```

## Order Checking
### EasyMock

```java
Control control = createStrictControl();

List one = control.createMock(List.class);
List two = control.createMock(List.class);

expect(one.add("one")).andReturn(true);
expect(two.add("two")).andReturn(true);

control.replay();

someCodeThatInteractsWithMocks(one, two);

control.verify();
```

### Gmock

```java
def one = mock(List)
def two = mock(List)

ordered {
  one.add("one").returns(true)
  two.add("two").returns(true)
}

play {
  someCodeThatInteractsWithMocks(one, two)
}
```

## Times Verification and Argument Matchers

### EasyMock

```java
List mock = createMock(List.class);

mock.clear();
expectLastCall().times(3);

expect(mock.add(anyObject())).andReturn(true).atLeastOnce();

replay(mock);

someCodeThatInteractsWithMock(mock);

verify(mock);
```

### Gmock

```java
def mock = mock(List)

mock.clear().times(3)
mock.add(anything()).returns(true).atLeastOnce()

play {
  someCodeThatInteractsWithMock(mock)
}
```

## Custom Argument Matchers

### EasyMock

It is inconvenient to create a custom argument matcher in EasyMock.

First, you have to implement `IArgumentMatcher`:

```java
import org.easymock.IArgumentMatcher;
public class ThrowableEquals implements IArgumentMatcher {
  private Throwable expected;
  public ThrowableEquals(Throwable expected) {
    this.expected = expected;
  }
  public boolean matches(Object actual) {
    String actualMessage = ((Throwable) actual).getMessage();
    return expected.getClass().equals(actual.getClass())
        && expected.getMessage().equals(actualMessage);
  }
  public void appendTo(StringBuffer buffer) { ... }
}
```

Then, define a static method to report the matcher:

```java
public static <T extends Throwable> T eqException(T in) {
  reportMatcher(new ThrowableEquals(in));
  return null;
}
````

Finally, you can use the matcher:

```java
IllegalStateException e = new IllegalStateException("Operation not allowed.")
expect(mock.logThrowable(eqException(e))).andReturn(true);
```

### Gmock

In Gmock, all you need is just defining a closure:

```java
mock.logThrowable(match { it?.class == IllegalStateException && it.message == "Operation not allowed." }).returns(true)
```

# Gmock vs MockFor

## Basic Usages

### MockFor

```java
// A Stub's expectation is sequence independent
def stub = new StubFor(HashMap) // you have to mock a class instead of an interface
stub.demand.get { key ->
  assert 1 == key
  'one'
}
stub.demand.clear { ->
  throw new RuntimeException()
}
stub.use {
  def mockMap = new HashMap() // this object has to be created in the use closure
  someCodeThatInteractsWithMock(mockMap)
}
stub.expect.verify() // use of verify() is left to the user
```

### Gmock

```java
def mockMap = mock(Map)
mockMap.get(1).returns('one')
mockMap.clear().raises(RuntimeException)
play {
  someCodeThatInteractsWithMock(mockMap)
}
```

## Order Checking

### MockFor

```java
// A Mock's expectation is always sequence dependent
def mock = new MockFor(HashMap)
mock.demand.put { key, value ->
  assert 'one' == key
  assert 1 == value
}
mock.demand.put { key, value ->
  assert 'two' == key
  assert 2 == value
}
mock.use {
  def mockMap = new HashMap()
  someCodeThatInteractsWithMock(mockMap)
}
```

### Gmock

```java
def mockMap = mock(Map)
ordered {
  mockMap.put('one', 1)
  mockMap.put('two', 2)
}
play {
  someCodeThatInteractsWithMock(mockMap)
}
```

Gmock also support order checking of multiple mocks, while MockFor doesn't.

```java
def one = mock(Map)
def two = mock(Map)
ordered {
  one.put('one', 1)
  two.put('two', 2)
}
play {
  someCodeThatInteractsWithMocks(one, two)
}
```

## Times Verification

### MockFor

```java
mock = new MockFor(HashMap)
mock.demand.clear(3..3) {}
mock.demand.put(1..<Integer.MAX_VALUE) { key, value ->
  assert 1 == key
  assert 2 == value
}
mock.demand.get(0..<Integer.MAX_VALUE) { key ->
  assert 1 == key
  return 2
}
mock.use {
  def mockMap = new HashMap()
  someCodeThatInteractsWithMock(mockMap)
}
```

### Gmock

```java
def mockMap = mock(Map) {
  clear().times(3)
  put(1, 2).atLeastOnce()
  get(1).returns(2).stub()
}
play {
  someCodeThatInteractsWithMock(mockMap)
}
```

## Property Mocking

### MockFor

```java
def mock = new MockFor(HashMap)
mock.demand.setSomething { value -> assert 'value' == value }
mock.demand.getSomething { -> 'something' }
mock.use {
  def mockMap = new HashMap()
  someCodeThatInteractsWithMock(mockMap)
}
```

### Gmock

```java
def mockMap = mock(Map)
mockMap.something.set('value')
mockMap.something.returns('something')
play {
  someCodeThatInteractsWithMock(mockMap)
}
```

## Static Method Mocking

### MockFor

There are no differences between static method mocking and instance method mocking in MockFor.

```java
def mock = new MockFor(HashMap)
mock.demand.get(1..2) { -> 'static' }
mock.use {
  assert 'static' == HashMap.get()
  assert 'static' == new HashMap().get()
}
```

### Gmock

def mockMap = mock(HashMap)
mockMap.static.get().returns('static')
play {
  assert 'static' == HashMap.get()
  // this will not pass:
  // assert 'static' == new HashMap().get()
}

Or even shorter:

```java
mock(HashMap).static.get().returns('static')
play {
  assert 'static' == HashMap.get()
}
```

## Constructor Mocking

### MockFor

There is no constructor mocking in MockFor. You have to use ExpandoMetaClass instead.

```java
HashMap.metaClass.constructor = { String s ->
  assert 'one' == s
  new HashMap()
}
mock = new MockFor(HashMap)
mock.demand.get { key -> 'two' }
mock.demand.put { key, value -> assert 'three' == value }
mock.use {
  def mockMap = new HashMap('one')
  assert 'two' == mockMap.get(2)
  mockMap.put(3, 'three')
}
```

### Gmock

```java
mock(HashMap, constructor('one')) {
  get(anything()).returns('two')
  put(anything(), 'three')
}
play {
  def mockMap = new HashMap('one')
  assert 'two' == mockMap.get(2)
  mockMap.put(3, 'three')
}
```