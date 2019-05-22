# Testing with Abstract Base Classes (ABCs)

Abstract Base Classes (ABCs) are used throughout the Python SDK to define shared APIs and some shared implementations that child classes can be derived from. However, even though ABCs defined can contain partial implementation, when it comes to testing **we do not test Abstract Base Classes**.

ABCs can not be instantiated on their own, only their derived child classes can be. Furthermore, even the implementations they present can be modified by the child classes. Thus, it makes more sense to **test the child classes of ABCs for shared functionality**.

Consider the following classes:

```python

@six.add_metaclass(abc.ABCMeta)
class AbstractFoo(object):

    def do_foo(self):
        return "foo"

class FooBar(AbstractFoo):
    
    def do_bar(self):
        return "bar"

class FooBuzz(AbstractFoo):

    def __init__(self):
        self.foo_count = 0
        self.buzz_count = 0

    def do_foo(self):
        self.foo_count += 1
        return super(FooBuzz, self).do_foo()

    def do_buzz(self):
        self.buzz_count += 1
        return "buzz"
```

Instead of testing the ABC, use parametrization to write a test that passes for all child classes:

```python
@pytest.mark.describe("Foo objects")
class TestFoos(object):

    @pytest.mark.it(".do_foo method returns 'foo'")
    @pytest.mark.parametrize(
        "test_object",
        [pytest.param(FooBar(), id="FooBar"), pytest.param(FooBuzz(), id="FooBuzz")],
    )
    def test_do_foo_returns_foo(self, test_object):
        assert test_object.do_foo() == "foo"

    @pytest.mark.it("Counts .do_foo method calls on a FooBuzz object")
    def test_foobuzz_keeps_do_foo_count(self):
        fb = FooBuzz()
        assert fb.foo_count == 0
        fb.do_foo()
        assert fb.foo_count == 1
```

Note that depending on the complexity of the objects under test and the amoutnt of shared functionality, there are many different testing structures to consider - the above is just to illustrate the concept.