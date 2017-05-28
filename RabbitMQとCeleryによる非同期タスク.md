* https://www.rabbitmq.com/tutorials/tutorial-one-python.html
* https://hub.docker.com/_/rabbitmq/
* http://docs.celeryproject.org/en/latest/getting-started/first-steps-with-celery.html

Flaskアプリケーションでリクエストを受け付けてceleryに時間のかかる処理を投げ、ユーザーには即座にレスポンスを返すサンプル。


```
$ docker-compose up  # RebbitMQの起動
$ celery -A tasks worker --loglevel=info  # Celeryの起動
$ python main.py  # Flaskの起動
$ tail -f log.txt  # celeryによって更新されるファイルを監視
$ curl localhost:5000  # Flaskにリクエストを投げる。即座にレスポンスが返ってきて、時間を置いてlog.txtが更新される
```

```python
# main.py

from flask import Flask, render_template

from tasks import add

app = Flask(__name__)


@app.route("/")
def hello_world():
    add.delay(4, 4)
    return "ok"


def main():
    app.run(host="0.0.0.0", debug=True)


if __name__ == "__main__":
    main()
```

```python
# tasks.py

import datetime
import time

from celery import Celery


app = Celery("tasks", broker="pyamqp://localhost//")


@app.task
def add(x, y):
    time.sleep(3)
    with open("log.txt", "a") as w:
        w.write(datetime.datetime.now().strftime("%Y-%m-%dT%H:%M:%S\n"))
    return x + y
```

```yaml
# docker-compose.yml

version: '3'
services:
  rabbitmq:
    image: rabbitmq:3.6.9
    ports:
    - "5672:5672"
```