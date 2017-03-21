direnvのwikiに書いてあった

https://github.com/direnv/direnv/wiki/Python

.envrc に

```
layout python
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