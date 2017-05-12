あるアプリケーションで扱うタイムゾーンが決まっているなら、日付を扱うstrftimeやstrptime, nowなどは直接標準ライブラリの関数を呼び出すのではなく、アプリケーション固有の専用のモジュールに関数を作ってそこから呼び出すのが良いと思う。

Asia/Tokyoを扱うモジュールの例(pytzを使っている)

```
$ pip install pytz
```

```python
import datetime

import pytz


TZ_TOKYO = pytz.timezone("Asia/Tokyo")


class TZ(object):
    def __init__(self, tz) -> None:
        self.tz = tz

    def now(self):
        """ 現在のdatetimeを返す
        """
        return datetime.datetime.now(self.tz)

    def datetime(self, *args, **kwargs):
        return datetime.datetime(tzinfo=self.tz, *args, **kwargs)

    def strftime(self, dt, fmt: str) -> str:
        """ datetimeを文字列に変換
        """
        return dt.astimezone(self.tz).strftime(fmt)

    def strptime(self, string: str, fmt: str):
        """ 文字列をdatetimeに変換
        """
        return datetime.datetime.strptime(string, fmt).replace(
            tzinfo=self.tz)


tokyo = TZ(TZ_TOKYO)
utc = TZ(datetime.timezone.utc)
```