This section denotes how to develop for the Celery applications of the tor bots. See each of the original bots' repositories respective `celery-rewrite` branches for the source code where this applies.

## Tasks development

- `from a.b import c as foo` for a Celery task is just `foo = signature(‘a.b.c’)`
- call all other tasks asynchronously only, so `foo.delay(arg1, arg2, arg3)`
- an argument named `self` is available in each task. Treat it as if it’s in the context of an instantiated `Task` object from `task_base.py`
- each task has a set of resources available via `self` by default. At time of writing, that includes an HTTP client (`requests.Session` instance), praw client, and Redis client, lazily instantiated only when it is used for the first time.
- the `@app.task()` decorator before every celery task will stay the same 98% of the time. Just copy-paste because you don’t need to know what this does.
- Tasks should never return anything. Return values should be passed to calls to other tasks, or written out to other resources (praw instances, Redis clients, http calls, etc.)
- all tasks should be in a file named `tasks.py` in any given python module, for the purpose of automatically discovering all tasks (reasons why this is necessary given elsewhere)

## Task permissions

- routing tasks to queues is done so a worker with certain capabilities (e.g., tor mod Reddit login) can handle tasks that require those abilities.
- routing is handled in each repository’s `celeryconfig.py` file and combined across all of the bots through some voodoo magic in the `tor_worker` repository