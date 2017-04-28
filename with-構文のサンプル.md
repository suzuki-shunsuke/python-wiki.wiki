何か問題が起こったときに例外を起こし、その例外に基づいてユーザーに問題の詳細を表示する場合、
例外に情報を付与したいことがある。

例えば、ユーザーに複数のファイルをアップロードを許可するようなアプリケーションでは、
どのファイルの処理中にエラーが発生したのかといった情報を提示したいことがある。
その場合、例外が起こりうる全ての関数にパラメータとしてファイル名を渡すのは面倒であるし、
その関数の本来の処理には関係ないパラメータを渡したくはない。

そういった場合、with構文を使ってエラーをハンドリングし、情報を付与するのが有用である。

* https://docs.python.jp/3/reference/compound_stmts.html#with
* https://docs.python.jp/3/reference/datamodel.html#context-managers

以下に簡単なサンプルを示す。

```python
#!/usr/bin/env python


class Context(object):
    def __init__(self, **kwargs):
        self.kwargs = kwargs

    def __enter__(self):
        pass

    def __exit__(self, exc_type, exc_value, traceback):
        if exc_value:
            if hasattr(exc_value, "kwargs"):
                exc_value.kwargs.update(self.kwargs)
            else:
                exc_value.kwargs = self.kwargs


def parse(stream):
    raise ValueError("invalid format")


def main():
    filename = __file__
    try:
        with open(filename) as r, Context(filename=filename):
            parse(r)
    except ValueError as e:
        print(e.kwargs)


if __name__ == "__main__":
    main()
```

上記の例では parse 関数でファイルオブジェクトを処理しているが、
with構文を使うことでparse関数にファイル名を渡す必要がなくなっている。
上記の例はシンプルすぎて効果が良くわからないが、例外に渡したいパラメータの数が増えたり関数のネストが深くなると非常に効果が大きくなる。