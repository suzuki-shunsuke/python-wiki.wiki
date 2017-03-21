http://flake8.readthedocs.io/en/latest/index.html

## install

```
$ pip install flake8
```

## ignore

http://flake8.readthedocs.io/en/latest/user/ignoring-errors.html

ファイル全体

```python
# flake8: noqa
```

inlineで特定のエラーのみ

```python
# noqa: エラーコード[,...]
```

