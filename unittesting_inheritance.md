# Advanced pattern: Shared tests through inheritance

## Situation

There is an overlap between the functionality of two or more classes (generally due to a common parent), and for some reason you are unable, or do not wish to share tests via parametrization.

## Pattern

Consider the following file, `client.py`:

```python
class GenericClient(object):
    def method1(self):
        return 1

    def method2(self):
        return 2

class FooClient(GenericClient):
    def foo_method(self):
        return "foo"

class BarClient(GenericClient):
    def bar_method(self):
        return "bar"
```

Due to the overlap in `FooClient` and `BarClient` as a result of inheritance, it can sometimes make sense to mirror this overlap in the test structure. Test classes can also have an inheritance hierarchy after all. Consider the following file, `test_client.py`:

```python
class SharedTests(object):
    # Note that this class does NOT begin with the word Test and thus
    # is not automatically run by pytest

    @pytest.mark.it("Returns 1 when .method1() is called")
    def test_method1_returns_1(self, client):
        # Note that this method takes the "client" fixture as a parameter.
        # It will be defined in the child test class
        assert client.method1() == 1

    @pytest.mark.it("Returns 2 when .method2() is called")
    def test_method2_returns_2(self, client):
        assert client.method2() == 2

@pytest.mark.describe("FooClient")
class TestFooClient(SharedTests):

    @pytest.fixture
    def client(self):
        return FooClient()

    @pytest.mark.it("Returns 'foo' when .foo_method() is called")
    def test_foo_method_returns_foo(self, client):
        assert client.foo_method() == "foo"

@pytest.mark.describe("BarClient")
class TestBarClient(SharedTests):

    @pytest.fixture
    def client(self):
        return BarClient()

    @pytest.mark.it("Returns 'bar' when .bar_method() is called")
    def test_bar_method_returns_bar(self, client):
        assert client.bar_method() == "bar"
```

The output of the test module will look like this:

```cmd
test_client.py
FooClient
 [x] Returns 1 when .method1() is called
 [x] Returns 2 when .method2() is called
 [x] Returns 'foo' when .foo_method() is called

BarClient
 [x] Returns 1 when .method1() is called
 [x] Returns 2 when .method2() is called
 [x] Returns 'bar' when .bar_method() is called
```

As you can see, `FooClient` and `BarClient` can share tests without them having to be defined multiple times.

## Caveat

When following this pattern, inherited tests will all be run before the tests of the child class. This may have implications for the readability of the requirement output if there are additional tests for a shared method specific to one child class. You should take this into consideration before deciding to follow this pattern.

**Generally, if you can instead share tests via parametrization of tests or fixtures, that pattern is preferable.**