direnvのwikiに書いてあった

https://github.com/direnv/direnv/wiki/Python

## Requirement

* pyenv
* direnv

.envrc に

```
use python 2.7.13
```

と記載。

~/.direnvrc を作成

```
use_python() {
  local python_root=$HOME/.pyenv/versions/$1
  load_prefix "$python_root"
  layout_python "$python_root/bin/python"
}
```

この状態でディレクトリ配下に移動すると
Pythonのバージョンが自動で切り替わる。
.direnv/python-{version}/bin/activate がsourceされてライブラリも参照先も切り替わるみたい。
指定したバージョンのPythonをpyenv でインストールしていないと

```
~/.pyenv/versions/2.7.13/bin/python: No such file or directory
direnv: error exit status 127
```

といったエラーメッセージが表示されるのでインストールする

```
$ pyenv install 2.7.13
```