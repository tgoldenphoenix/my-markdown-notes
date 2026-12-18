# pytest Notes

Use `pytest` for almost every new Python project. It requires far less boilerplate, gives dramatically clearer failure diffs, and handles async code (`asyncssh` / `textual`) and fixtures cleanly; use `unittest` only when you need zero external dependencies (strict standard-library-only environments).

## How to monkeypatch/mock modules and environments

Sometimes tests need to invoke functionality which depends on global settings or which invokes code which cannot be easily tested such as network access. The `monkeypatch` fixture helps you to safely set/delete an attribute, dictionary item or environment variable, or to modify `sys.path` for importing.

## Fixtures

In testing, a `fixture` provides a defined, reliable and consistent context for the tests. This could include environment (for example a database configured with known parameters) or content (such as a dataset).

## `unittest.mock` — mock object library

`unittest.mock` is a library for testing in Python. It allows you to replace parts of your system under test with mock objects and make assertions about how they have been used.

[`Mock`](https://docs.python.org/3/library/unittest.mock.html#unittest.mock.Mock "unittest.mock.Mock") and `MagicMock` objects create all attributes and methods as you access them and store details of how they have been used. You can configure them, to specify return values or limit what attributes are available, and then make assertions about how they have been used:
