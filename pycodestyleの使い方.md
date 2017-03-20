## Install

```
$ pip install pycodestyle
```

## Usage

```
$ pycodestyle ファイル名...
```

## 設定

* ユーザーレベル
  * XDG_CONFIG_HOME/pycodestyle
  * ~/.config/pycodestyle (XDB_CONFIG_HOMEが定義されていない場合)
* プロジェクトレベル
  * setup.cfg file か tox.ini の [pycodestyle]セクション

例

```
[pycodestyle]
ignore = E226,E302,E41
max-line-length = 160
```

[エラーコードの一覧](https://pycodestyle.readthedocs.io/en/latest/intro.html#error-codes)