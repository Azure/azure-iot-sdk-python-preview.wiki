# Unit Testing

## File Structure
The Azure IoT Python libraries we maintain are covered by unittests. These unittests are maintained in a package called `tests`, directly inside any top-level package directory in the [Azure IoT Python mono-repository](https://github.com/Azure/azure-iot-sdk-python-preview). The test structure should mostly mirror the structure of the packages under test (in this example, `azure.iot.device`).

e.g.
```
azure-iot-device
+-- azure
|   +-- iot
|       +-- device
|           +-- iothub
|           |   +-- sync_clients.py
|           |   +-- sync_inbox.py
|           |   +-- ...
|           +-- provisioning
|               +-- registration_client.py
|               +-- registration_client_factory.py
|               +-- ...
+-- tests
    +-- iothub
    |   +-- test_sync_clients.py
    |   +-- test_sync_inbox.py
    |   +-- ...
    +-- provisioning
        +-- test_registration_client.py
        +-- test_registration_client_factory.py
        +-- ...
```

## Tooling

We use [pytest](https://docs.pytest.org/en/latest/) as our testing framework, along with the extensions [pytest-mock][pytest-mock-link], [pytest-asyncio][pytest-asyncio-link], and [pytest-testdox][pytest-testdox-link].

## Test Semantics

We use features of [pytest-testdox][pytest-testdox-link] to allow us to tailor the testing output to our liking with the use of the decorators `pytest.mark.describe` and `pytest.mark.it`. 

### `pytest.mark.describe`
This decorator is used for a test class to "describe" the item that is under test. This will be a noun.

### `pytest.mark.it`
This decorator is used for a test function within a test class to provide the requirement that is being tested. This will be a sentence fragment, in indicative-mood third-person present tense, where the subject is implied as the noun defined with `pytest.mark.describe`.

Or more plainly, write it as if the sentence begins with "it", and describe what "it" does, where "it" refers to the item under test, i.e. what you wrote in `pytest.mark.describe`

```python
@pytest.mark.describe("FooClient")
class TestFooClient(object):
    
    @pytest.mark.it("Returns 'bar' when .bar method is called")
    def test_calling_bar_returns_(self):
        assert Foo().bar() == "bar"
```

While `pytest.mark.it` should spell out the requirement under test, the actual test name itself should refer to what the test *does*. This is generally (but not *always*) fairly similar.

## Test Structure

The goal of unittests to not only verify the function of our codebase, but also to serve as a "requirements document", outlining the exact expected functionality. As a result, the idea is to structure tests around clear and verifiable "requirements".

For instance, instead of the scenario based test:

```python
@pytest.mark.it("Correctly instantiates FooClient")
def test_instantiates_correctly():
    foo = FooClient()

    assert foo.bar == "buzz"
    assert foo.tls_type == ssl.PROTOCOL_TLSv1_2
    assert foo.check_hostname is True
    assert foo.verify_mode == ssl.CERT_REQUIRED

```

It would be preferable to break it down to validate each individual logical requirement:

```python
@pytest.mark.describe("FooClient - Instantiation")
class TestInstantiation(object):

    @pytest.mark.it("Sets .bar attribute to 'buzz'")
    def test_sets_bar(self):
        foo = FooClient()

        assert foo.bar == "buzz"

    @pytest.mark.it("Configures TLS/SSL context")
    def test_configure_tls_context(self):
        foo = FooClient()

        assert foo.tls_type == ssl.PROTOCOL_TLSv1_2
        assert foo.check_hostname is True
        assert foo.verify_mode == ssl.CERT_REQUIRED
```

This allows for the most informative testing_output

```cmd
test_foo.py
FooClient - Instantiation
 [x] Sets .bar attribute to 'buzz'
 [x] Configures TLS/SSL context
```

Furthermore, you can use parametrization to verify that a test is valid for a variety of inputs:

```python
@pytest.mark.describe("FooClient - Publish")
class TestPublish(object):

    @pytest.mark.it("Publishes message via bar")
    @pytest.mark.parametrize(
        "qos",
        [pytest.param(0, id="QoS 0"), pytest.param(1, id="QoS 1"), pytest.param(2, id="QoS 2")],
    )
    def test_publish_message_with_bar(self, mocker, qos):
        foo = FooClient()
        mock_bar = mocker.mock(foo, 'bar')
        foo.publish("message", qos=qos)

        assert my_message.sent
        assert mock_bar.call_count == 1
        assert mock_bar.call_args == mocker.call(message, qos)
```
```cmd
test_foo.py
FooClient - Publish
 [x] Publishes message via bar[QoS 1]
 [x] Publishes message via bar[QoS 2]
 [x] Publishes message via bar[QoS 3]
```

There should be a test for **every** defined behavior of the class or module under test so that our unittest output can serve as a complete requirements document which spells out the exact functionality.

Make sure to test
- Optional arguments
- Bad inputs that raise errors
- Different scenarios/configurations
- Handling errors thrown by dependencies
- Callbacks are resolved
- etc.

Remember, **every requirement is a test**!

## What to test?
*Generally*, test everything in a module but convention-private helper methods/functions (i.e. those that begin with an underscore). Those will be implicitly tested by the testing of functions/methods that rely upon them. If a helper method is sufficiently complex that it seems like it shoud be tested separately, this likely suggests a deficiency in design.

We do not consider the idea of a "helper class" to exist in the same way. If something is sufficiently complex to be it's own class within the module, it probably should be tested separately.

Note also that callbacks must **ALWAYS** be tested, no matter how they are defined (convention-private definition, inner-function definition, etc.).

Testing for bad inputs is much more important at the user-facing API surface, and should be more robust there, wheras deeper in the stack, adherance to the docstring type contract can generally be assumed. Special care should, however, be paid to bad inputs and error handling between architectural layers.

## Use of mocks
As previously mentioned, one of the extensions we use for our tesing is [pytest-mock][pytest-mock-link], which provides functionality via the usage of the `mocker` fixture that can be used in a test like any other fixture. We do **NOT** use the `unittest.mock` package. This is because `mocker` provides access to the contents of `unittest.mock` in a way that is more agreeable to the `pytest` syntax - to also use `unittest.mock` would mean having two different references to the same package, which could thus have different package versions, and lead to unexpected behavior.

Since, in Python, unit-testing is kind of a unit/integration testing hybrid, usage of mocks should tend to be limited to places where it is strictly necessary or desirable from a design standpoint. For instance, mocking I/O, or a lower level of product architecture. Generally, try to not mock objects, methods or functions within the same level of architecture without a positive reason. Instead, use `mocker.spy` or `mocker.stub` wherever you can.

```python
@pytest.mark.describe("FooClient")
class TestFooClient(object):

    @pytest.mark.it("Returns stored value upon call to .bar method")
    def test_bar_method_returns_stored_value(self, mocker):
        foo = FooClient()
        stored_value = 3
        foo.store(stored_value)
        # No need to mock the valuemanager, let it operate as normal
        mocker.spy(foo.valuemanager, "get")

        res = foo.bar()
        assert res == stored_value
        assert foo.valuemanager.get.call_count == 1


    @pytest.mark.it("Sends an HTTP request upon call to .buzz method")
    def test_buzz_method_makes_http_request(self, mocker):
        foo = FooClient()
        # Mock the I/O layer of the stack so it does not actually run
        foo.httpclient = mocker.MagicMock()

        foo.bar()
        assert foo.httpclient.send.call_count == 1
```

Note that [testing with mocks on asynchronous code is tricky](./unittesting_async).

## Organizing Tests: More art than science

As mentioned above, the goal of our testing is not just to have a suite of tests that allow us confidence in our product, but also that we can use the testing output as a legible requirements document. Because of this restriction, sometimes there is less leeway to get creative with test organization and structure. **Readability of testing output will always take precedence over the beauty of the test code!!**

Nontheless, we still also want to optimize test code to avoid repetition wherever possible, and to keep the overall testing code as silm as possible. Depending on the complexity of the objects and methods under test, there are various approaches, of varying complexity that can be taken. Some are outlined in other articles within this wiki.

The idea here is that, in order to achieve the goal of efficient test code, that is also highly readable, one must approach testing as more of an "art" than a "science". There is not a one-size fits all solution, and different approaches will have to be taken to optimally test different parts of the stack.

[pytest-asyncio-link]: https://github.com/pytest-dev/pytest-asyncio
[pytest-mock-link]: https://github.com/pytest-dev/pytest-mock/
[pytest-testdox-link]: https://github.com/renanivo/pytest-testdox