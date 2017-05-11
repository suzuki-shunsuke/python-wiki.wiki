```python
from multiprocessing import Pool
import time
import timeit


def req(a):
    time.sleep(0.01)
    return a * 2


def normal():
    return dict((i, req(i)) for i in range(100))


def _multi(i):
    return (i, req(i))


def multi(i):
    with Pool(i) as p:
        return dict(p.imap(_multi, range(100)))


def main():
    print(timeit.timeit(stmt="normal()", setup="from __main__ import normal", number=10))
    for i in range(1, 10):
        print(i, timeit.timeit(stmt="multi2({})".format(i), setup="from __main__ import multi2", number=10))


if __name__ == "__main__":
    main()
```