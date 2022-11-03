## What are wheels?

Wheels are the new standard of Python distribution and are intended to replace eggs.
Python으로 작성한 코드를 publish 할 때 사용한다.

사용하려면 [wheel](https://pypi.org/project/wheel/) 을 설치해야 한다. 

```
pip install wheel
```

설치되어 있지 않다면 `bdist_wheel` 이 없다는 에러가 발생할 수 있다.

```
  error: invalid command 'bdist_wheel'
```

## References

* [https://pythonwheels.com](https://pythonwheels.com)
* [Python Packaging User Guide](https://packaging.python.org/en/latest/)