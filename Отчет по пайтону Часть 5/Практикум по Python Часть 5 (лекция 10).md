# Практикум по Python (Лекция 10)

### Задание 1. Усреднение последовательности

```python
n, m = map(int, input().split())
a = [float(x) for x in input().split()]

for _ in range(m):
    b = [0.0] * n
    b[0] = (2 * a[0] + a[1]) / 3
    b[n - 1] = (2 * a[n - 1] + a[n - 2]) / 3

    for i in range(1, n - 1):
        b[i] = (a[i - 1] + a[i] + a[i + 1]) / 3

    a = b

print(*a)
```

### Задание 2. Сортировка по абсолютному значению

```python
n = int(input())
a = [int(x) for x in input().split()]

a.sort(key=lambda x: abs(x) * 2 + (1 if x > 0 else 0))

print(*a)
```

### Задание 3. Гербафрика

```python
word = input().strip()
n = int(input())

d = {}
for _ in range(n):
    key = input().strip()
    val = input().strip()
    d[key] = val

for i in range(1, len(word)):
    left = word[:i]
    right = word[i:]
    if left in d and right in d:
        print(d[left] + d[right])
        break
```

### Задание 4. Транспонирование матрицы

```python
n, m = map(int, input().split())

a = []
for _ in range(n):
    row = [int(x) for x in input().split()]
    a.append(row)

for j in range(m):
    new_row = []
    for i in range(n):
        new_row.append(a[i][j])
    print(*new_row)
```

### Задание 5. Дроны и горностаевая моль

```python
import math
import sys

input = sys.stdin.readline

w, h, s = map(int, input().split())
n = int(input())

points = []
for _ in range(n):
    x, y = map(float, input().split())
    points.append((x, y))


def get_key(p):
    x, y = p
    k = int(x // s)
    if k % 2 == 0:
        return (k, y, x)
    else:
        return (k, -y, x)


points = sorted(points, key=get_key)

total_dist = 0.0
for i in range(n - 1):
    x1, y1 = points[i]
    x2, y2 = points[i + 1]
    total_dist += math.sqrt((x2 - x1) ** 2 + (y2 - y1) ** 2)

print(total_dist)
```