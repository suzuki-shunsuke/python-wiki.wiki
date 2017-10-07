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

---

```
if pyenv {
  pyenv install -s 2.7.13
}
if pyenv-virtualenv {
  pyenv shell default
}
if direnv {
  copy .envrc
  direnv allow
  if pip-tools {
    pip install pip-tools
    pip-sync requirements.txt requirements.dev.txt
  } else {
    pip install -r requirements.txt
  }
} else {
  if virtualenv {
    pip install virtualenv
    virtualenv env
    source env/bin/activate
    if pip-tools {
      pip install pip-tools
      pip-sync requirements.txt requirements.dev.txt
    } else {
      pip install -r requirements.txt
    }
  }
}
```

---

```
if install_ansible {
  if use_pyenv {
    input python_version
    pyenv install -s $python_version
    pyenv local $python_version
    pyenv shell $python_version
  }
  pip install --upgrade pip
  if use_virtualenv {
    pip install virtualenv
    virtualenv env
    source env/bin/activate
  }
  if use_pip_tools {
    pip install pip-tools
    pip-compile requirements.in
    pip-sync requirements.txt
  } else {
    pip install -r requirements.txt
  }
}
```