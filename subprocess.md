## 戻り値、標準出力、標準エラー出力が欲しい

```python
 p = subprocess.Popen(
    ['sh', 'cmdsample.sh'],
     stdin=subprocess.PIPE,
     stdout=subprocess.PIPE,
     stderr=subprocess.PIPE,
     shell=False)
print(p.wait())  # 戻り値
print(p.stdout.read())  # 標準出力
print(p.stderr.read())  # 標準エラー出力
```

## 標準入力を渡したい

> stdin, stdout および stderr には、実行するプログラムの標準入力、標準出力、および標準エラー出力のファイルハンドルをそれぞれ指定します。
> 有効な値は PIPE、DEVNULL、既存のファイル記述子 (正の整数)、既存のファイルオブジェクトおよび None

## パイプで他のコマンドにつなぎたい


## シェル


## 失敗したら例外を起こしたい
