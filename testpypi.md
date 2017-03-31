## testpypiに登録したバッページの依存パッケージのインストールに失敗する場合

https://freedom-man.com/blog/python-pypi-cli/

> 依存関係にあるパッケージもtestpypiにある必要があるのでインストールに失敗する場合があります。
> なのでメタデータがちゃんと登録できているか、ソース配布物がちゃんとアップロードされているかの確認がtestpypiの主な目的になります。

依存パッケージのclickのインストールに失敗していてなぜかと思ったらそういうことだった。

```
❯ pip install -i https://testpypi.python.org/pypi exvar         
Collecting exvar
  Using cached https://testpypi.python.org/packages/<hogehoge>/exvar-1.0.5.tar.gz
Collecting click (from exvar)
  Could not find a version that satisfies the requirement click (from exvar) (from versions: )
No matching distribution found for click (from exvar)
```