## 処理系

* systemのpython
* pyenv

## バージョン管理

* pyenv(.python-version)
* direnv(.envrc)

## ライブラリ

* virtualenv + direnv (.direnv)
* virtualenv (env)
* pyenv-virtualenv (グローバル)
* システム

## ツール

* pyenv
* virtualenv
* direnv
* pip-tools
* pyenv-virtualenv

---

```
pyenv install -s 2.7.13
```

```
virtualenv env
source env/bin/activate
```

```
direnv allow
```

```
pip install -r requirements.txt
```

```
pip-sync requirements.txt requirements.dev.txt
```