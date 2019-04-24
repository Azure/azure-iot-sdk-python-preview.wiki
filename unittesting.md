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

## Testing with Async/Await

Our tooling is currently flawed for testing coroutine functions, as coroutine functions return `asyncio.Future` objects rather than the result of the call. This makes mocking tricky, even when using both the [pytest-mock][pytest-mock-link] and [pytest-asyncio][pytest-asyncio-link] extensions.

In order to mock a coroutine function/method to A) return a value, and B) not hang forever, do something like the following:

```python
async def create_completed_future(result=None):
    f = asyncio.Future()
    f.set_result(result)
    return f

@pytest.mark.describe("Foo - Bar")
class TestBar(object):

    @pytest.mark.it("Returns 'buzz' when called")
    async def test_returns_buzz(self, mocker):
        foo = FooClient()

        mocker.patch(foo, "bar", return_value=(await create_completed_future("buzz")))

        res = await foo.bar()

        assert res == "buzz"
```

As you can see, by returning a completed future the mocked coroutine method was able to be compatible with the `await` syntax. Additionally, the result of the future was set to the mocked return value, which was then transferred to the variable `res` after the `await` was resolved.


[pytest-asyncio-link]: https://github.com/pytest-dev/pytest-asyncio
[pytest-mock-link]: https://github.com/pytest-dev/pytest-mock/
[pytest-testdox-link]: https://github.com/renanivo/pytest-testdox