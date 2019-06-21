```python
class Car(object):

    def __init__(self):
        self.trunk_open = False

    def start(key):
        if key:
            return "vrooom!"
        else:
            raise KeyError

    def open_trunk():
        self.trunk_open = True

    def close_trunk():
        self.trunk_open = False
```

```python
@pytest.mark.describe("Car")
class TestCar(object):

    @pytest.mark.it("Requires a key to start")
    def test_requires_key(self):
        c = Car()
        with pytest.raises KeyError:
            c.start(None)

    @pytest.mark.it("Goes 'vrooom!' when started")
    def test_goes_vroom_on_start(self):
        c = Car()
        k = Key()
        assert c.start(k) == "vrooom!"

    @pytest.mark.it("Has trunk that can be opened")
    def test_trunk_opens(self):
        c = Car()
        assert not c.trunk_open
        c.open_trunk()
        assert c.trunk_open

    @pytest.mark.it("Has trunk that can be closed")
    def test_trunk_closes(self):
        c = Car()
        c.open_trunk()
        assert c.trunk_open
        c.close_trunk()
        assert not c.trunk_open

```

```cmd
FooClient - Publish
 [x] Publishes message via bar[QoS 1]
 [x] Publishes message via bar[QoS 2]
 [x] Publishes message via bar[QoS 3]
```