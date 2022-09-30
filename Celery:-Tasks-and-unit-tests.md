To test task behavior in unit tests the preferred method is mocking.

A Celery task is much like a web view, in that it should only define how to perform the action in the context of being called as a task.

This means that optimally tasks only handle things like serialization, message headers, retries, and so on, with the actual logic implemented elsewhere.

Say we had a task like this:

```python
from .models import Product

@app.task(bind=True)
def send_order(self, product_pk, quanity, price):
    price = Decimal(price)

    # models are passed by id, not serialized.
    product = Product.objects.get(product_pk)

    try:
        product.order(quantity, price)
    except OperationalError as exc:
        raise self.retry(exc=exc)
```

Note: A task being bound means the first argument to the task will always be the task instance (`self`). which means you do get a `self` argument as the first argument and can use the Task class methods and attributes.

You could write unit tests for this task, using mocking like in this example:

```
from pytest import raises

from celery.exceptions import Retry

from unittest.mock import patch

from proj.models import Product
from proj.tasks import send_order

class test_send_order:

    @patch('proj.tasks.Product.order')  # < patching Product in module
    def test_success(self, product_order):
        product = Product.objects.create(
            name='Foo',
        )
        send_order(product.pk, 3, Decimal(30.3))
        product_order.assert_called_with(3, Decimal(30.3))

    @patch('proj.tasks.Product.order')
    @patch('proj.tasks.send_order.retry')
    def test_failure(self, send_order_retry, product_order):
        product = Product.objects.create(
            name='Foo',
        )

        # Set a side effect on the patched methods
        # so that they raise the errors we want.
        send_order_retry.side_effect = Retry()
        product_order.side_effect = OperationalError()

        with raises(Retry):
            send_order(product.pk, 3, Decimal(30.6))
```

## `pytest`

### Enabling

Celery initially ships the plugin in a disabled state, to enable it you can either:

* `pip install celery[pytest]`
* `pip install pytest-celery`
* or add an environment variable `PYTEST_PLUGINS=celery.contrib.pytest`
* or add `pytest_plugins = ("celery.contrib.pytest", )` to your root `conftest.py`

### Marks

The `celery` mark enables you to override the configuration used for a single test case:

```
@pytest.mark.celery(result_backend='redis://')
def test_something():
    ...
```

or for all the test cases in a class:

```python
@pytest.mark.celery(result_backend='redis://')
class test_something:

    def test_one(self):
        ...

    def test_two(self):
        ...
```

