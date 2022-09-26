## What's a Task Queue?

Task queues are used as a mechanism to distribute work across threads or machines.

A task queue's input is a unit of work called a task. Dedicated worker processes constantly monitor task queues for new work to perform. 

Celery communicates via messages, usually using a broker to mediate between clients and workers. To initiate a task the client adds a message to the queue, the broker then delivers that message to a worker.

A Celery system can consist of multiple workers and brokers, giving way to high availability and horizontal scaling. Celery is written in Python, but the protocol can be implemented in any language. In addition to Python, there's node-celery and node-celery-ts for Node.js, and a PHP client.

Language interoperability can also be achieved exposing an HTTP endpoint and having a task that requests it (webhooks).

## First Steps with Celery

Celery is a task queue with batteries included. It's easy to use so that you can get started without learning the full complexities of the problem it solves. It's designed around best practices so that your product can scale and integrate with other languages, and it comes with the tools and support you need to run such a system in production.

In this tutorial you'll learn the absolute basics of using Celery.

Learn about;

* Choosing and installing a message transport (broker)
* Installing Celery and creating your first task
* Starting the worker and calling tasks
* Keeping track of tasks as they transition through different states, and inspecting return values

## Application

The first thing you need is a Celery instance. We call this.the *Celery application* or just *app* for short. As this instance is used as the entry-point for everything you want to do in Celery, like creating tasks and managing workers, it must be possible for other modules to import it.

Let's create the file `tasks.py`:

```python
from celery import Celery

app = Celery('tasks', broker='pyamqp://guest@localhost//')

@app.task
def add(x, y):
    return x + y
```

The first argument to `Celery` is the name of the current module. This is only needed so that names can be automatically generated when the tasks are defined in the *__main__* module.

The second argument is the broker keyword argument, specifying the URL of the message broker you want to use.

## Running the Celery worker server

You can now run the worker by executing our program with the `worker` argument:

```
celery -A tasks worker --loglevel=INFO
```

