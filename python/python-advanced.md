# 🐍 Python Advanced Cheatsheet

Advanced Python concepts for experienced developers. Covers decorators, generators, metaprogramming, concurrency, and more.

---

## 🚀 Advanced Data Structures

### Collections Module

```python
from collections import namedtuple, deque, Counter, defaultdict, OrderedDict

# Namedtuple - Create tuple with field names
Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(p.x, p.y)  # 10 20

# deque - Fast append/pop from both ends
dq = deque([1, 2, 3])
dq.appendleft(0)  # [0, 1, 2, 3]
dq.pop()          # [0, 1, 2]

# Counter - Count hashable objects
cnt = Counter(['apple', 'banana', 'apple', 'orange', 'banana', 'apple'])
print(cnt)  # Counter({'apple': 3, 'banana': 2, 'orange': 1})
print(cnt.most_common(2))  # [('apple', 3), ('banana', 2)]

# defaultdict - Dictionary with default value factory
d = defaultdict(list)
d['key'].append(1)  # No KeyError, creates empty list

# OrderedDict - Remember insertion order (Python 3.7+ dicts preserve order)
od = OrderedDict([('a', 1), ('b', 2), ('c', 3)])
```

### Advanced Dictionary Operations

```python
# Dictionary comprehensions
squares = {x: x**2 for x in range(6)}
print(squares)  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# Merging dictionaries (Python 3.9+)
dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}
merged = dict1 | dict2  # {'a': 1, 'b': 2, 'c': 3, 'd': 4}

# Dictionary with fromkeys()
keys = ['name', 'age', 'city']
defaults = dict.fromkeys(keys, 'Unknown')
print(defaults)  # {'name': 'Unknown', 'age': 'Unknown', 'city': 'Unknown'}
```

### Dataclasses

```python
from dataclasses import dataclass, field
from typing import List
from datetime import datetime

@dataclass
class Person:
    name: str
    age: int
    emails: List[str] = field(default_factory=list)
    created_at: datetime = field(default_factory=datetime.now)

# Usage
person = Person("Alice", 30, ["alice@email.com"])
print(person)  # Automatic __repr__
print(person.name)  # Attribute access
```

---

## 🔧 Decorators & Generators

### Custom Decorators

```python
import functools
import time

# Timing decorator
def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

# Logging decorator
def logger(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with args: {args}, kwargs: {kwargs}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned: {result}")
        return result
    return wrapper

# Retry decorator
def retry(max_attempts=3, delay=1):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            attempts = 0
            while attempts < max_attempts:
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    attempts += 1
                    if attempts == max_attempts:
                        raise
                    time.sleep(delay)
            return None
        return wrapper
    return decorator

# Usage
@timer
@logger
def fibonacci(n):
    return n if n <= 1 else fibonacci(n-1) + fibonacci(n-2)

@retry(max_attempts=3, delay=2)
def unreliable_function():
    import random
    if random.random() < 0.7:
        raise Exception("Random failure")
    return "Success"
```

### Class Decorators

```python
def singleton(cls):
    instances = {}
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance

@singleton
class DatabaseConnection:
    def __init__(self):
        print("Creating database connection")

# Both instances will be the same
conn1 = DatabaseConnection()
conn2 = DatabaseConnection()
print(conn1 is conn2)  # True
```

### Generators and Yield

```python
# Simple generator
def fibonacci_generator(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

# Usage
for num in fibonacci_generator(10):
    print(num)  # 0 1 1 2 3 5 8 13 21 34

# Generator with send() and close()
def accumulator():
    total = 0
    while True:
        value = yield total
        if value is not None:
            total += value

acc = accumulator()
next(acc)  # Start generator
print(acc.send(10))  # 10
print(acc.send(5))   # 15

# Generator expressions
squares = (x**2 for x in range(10))  # Memory efficient
print(sum(squares))  # 285
```

---

## 🌐 Modules & Packages

### Advanced Import Techniques

```python
# Dynamic imports
import importlib
module_name = 'math'
math_module = importlib.import_module(module_name)
print(math_module.sqrt(16))

# Relative imports (in package structure)
# from .module import function
# from ..parent_package import module

# Import hooks with __import__
module = __import__('os.path', fromlist=['basename'])
print(module.basename('/path/to/file.txt'))  # file.txt

# Lazy imports
def get_module(module_name):
    def lazy_import():
        import importlib
        return importlib.import_module(module_name)
    return lazy_import

get_math = get_module('math')
math_module = get_math()
```

### Package Structure

```
my_package/
├── __init__.py
├── module1.py
├── subpackage/
│   ├── __init__.py
│   └── module2.py
└── utils.py
```

### Virtual Environments

```bash
# Create virtual environment
python -m venv myenv

# Activate (Windows)
myenv\Scripts\activate

# Activate (macOS/Linux)
source myenv/bin/activate

# Install packages
pip install -r requirements.txt

# Save requirements
pip freeze > requirements.txt

# Deactivate
deactivate
```

---

## 🧪 Testing & Debugging

### Unit Testing with pytest

```python
# test_calculator.py
import pytest
from calculator import Calculator

class TestCalculator:
    def setup_method(self):
        self.calc = Calculator()

    def test_add(self):
        assert self.calc.add(2, 3) == 5

    def test_divide_by_zero(self):
        with pytest.raises(ZeroDivisionError):
            self.calc.divide(10, 0)

    @pytest.mark.parametrize("a,b,expected", [
        (1, 2, 3),
        (-1, 1, 0),
        (0, 0, 0)
    ])
    def test_add_multiple_cases(self, a, b, expected):
        assert self.calc.add(a, b) == expected

# Run tests: pytest test_calculator.py -v
```

### Mocking with unittest.mock

```python
from unittest.mock import Mock, patch, MagicMock
import requests

# Simple mocking
mock_service = Mock()
mock_service.get_data.return_value = {"id": 1, "name": "Test"}
result = mock_service.get_data()
assert result["name"] == "Test"

# Patching external calls
@patch('requests.get')
def test_api_call(mock_get):
    mock_response = Mock()
    mock_response.status_code = 200
    mock_response.json.return_value = {"data": "test"}
    mock_get.return_value = mock_response

    response = requests.get('https://api.example.com')
    assert response.status_code == 200
    mock_get.assert_called_once_with('https://api.example.com')
```

### Advanced Debugging

```python
# pdb - Python debugger
import pdb

def complex_function(data):
    processed_data = []
    for item in data:
        if item > 10:
            pdb.set_trace()  # Breakpoint
            processed_data.append(item * 2)
    return processed_data

# remote-pdb for remote debugging
# pip install remote-pdb
from remote_pdb import RemotePdb
RemotePdb('127.0.0.1', 4444).set_trace()
```

---

## 💡 Concurrency

### Threading

```python
import threading
import time
from concurrent.futures import ThreadPoolExecutor

def worker(name, duration):
    print(f"Worker {name} started")
    time.sleep(duration)
    print(f"Worker {name} finished")
    return f"Result from {name}"

# Using ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=3) as executor:
    futures = [
        executor.submit(worker, f"W{i}", i)
        for i in range(1, 4)
    ]
    results = [future.result() for future in futures]

print(results)
```

### Multiprocessing

```python
import multiprocessing
import time

def cpu_intensive(n):
    print(f"Processing {n}")
    result = sum(i * i for i in range(n))
    return result

if __name__ == "__main__":
    numbers = [10000, 20000, 30000, 40000]

    # Using ProcessPoolExecutor
    from concurrent.futures import ProcessPoolExecutor
    with ProcessPoolExecutor() as executor:
        results = list(executor.map(cpu_intensive, numbers))

    print(results)
```

### Asyncio

```python
import asyncio
import aiohttp
import time

async def fetch_url(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    urls = [
        'https://api.github.com',
        'https://api.github.com/users',
        'https://api.github.com/repos'
    ]

    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
        return len(results)

# Run async code
async def run_async():
    start = time.time()
    result = await main()
    print(f"Fetched {result} URLs in {time.time() - start:.2f} seconds")

asyncio.run(run_async())
```

---

## 📊 File Formats & Data

### JSON Processing

```python
import json

# Reading and writing JSON
data = {
    "name": "John",
    "age": 30,
    "hobbies": ["reading", "coding"]
}

# Write to file
with open('data.json', 'w') as f:
    json.dump(data, f, indent=2)

# Read from file
with open('data.json', 'r') as f:
    loaded_data = json.load(f)

# Pretty print JSON string
json_string = json.dumps(data, indent=2, sort_keys=True)

# Custom JSON encoder
from datetime import datetime

class DateTimeEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, datetime):
            return obj.isoformat()
        return super().default(obj)

timestamped_data = {
    "timestamp": datetime.now()
}
json.dumps(timestamped_data, cls=DateTimeEncoder)
```

### CSV Processing

```python
import csv

# Reading CSV
with open('data.csv', 'r') as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(f"Name: {row['name']}, Age: {row['age']}")

# Writing CSV
data = [
    {'name': 'Alice', 'age': 30},
    {'name': 'Bob', 'age': 25}
]

with open('output.csv', 'w', newline='') as f:
    fieldnames = ['name', 'age']
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(data)
```

### XML Processing

```python
import xml.etree.ElementTree as ET

# Parse XML
xml_string = """<?xml version="1.0"?>
<person>
    <name>John Doe</name>
    <age>30</age>
    <emails>
        <email type="work">john@work.com</email>
        <email type="home">john@home.com</email>
    </emails>
</person>"""

root = ET.fromstring(xml_string)
name = root.find('name').text
age = root.find('age').text

# Iterate through elements
for email in root.findall('emails/email'):
    email_type = email.get('type')
    email_value = email.text
    print(f"{email_type}: {email_value}")
```

---

## 🛠️ System Integration

### Subprocess Management

```python
import subprocess
import shlex

# Run external command
result = subprocess.run(['ls', '-la'], capture_output=True, text=True)
print(result.stdout)

# Run with shell (be careful with user input)
result = subprocess.run('echo "Hello World"', shell=True, capture_output=True)

# Complex command with arguments
cmd = 'grep -r "pattern" /path/to/directory'
args = shlex.split(cmd)
result = subprocess.run(args, capture_output=True)

# Real-time output
process = subprocess.Popen(['ping', 'google.com'], stdout=subprocess.PIPE, text=True)
for line in process.stdout:
    print(line.strip())
```

### OS and System Operations

```python
import os
import sys
import pathlib
import shutil
import platform

# Path operations
current_dir = pathlib.Path.cwd()
file_path = current_dir / 'data' / 'file.txt'

# Create directories
os.makedirs('new_directory', exist_ok=True)

# File operations
if file_path.exists():
    print(f"File size: {file_path.stat().st_size}")
    print(f"Modified: {file_path.stat().st_mtime}")

# Environment variables
home_dir = os.getenv('HOME', os.getenv('USERPROFILE'))
os.environ['MY_VAR'] = 'value'

# System information
print(f"OS: {platform.system()} {platform.release()}")
print(f"Python version: {sys.version}")
print(f"Platform: {platform.platform()}")
```

---

## 📚 Advanced Resources

| Resource | Description |
|----------|-------------|
| [Effective Python](https://effectivepython.com/) | Book by Brett Slatkin - 90 specific ways to write better Python |
| [Fluent Python](https://www.oreilly.com/library/view/fluent-python-2019/9781492056348/) | Book by Luciano Ramalho - Python's core features |
| [Python Tricks Book](https://realpython.com/products/python-tricks-book/) | Collection of Python idioms and best practices |
| [Real Python](https://realpython.com/) | High-quality Python tutorials and articles |
| [Python Documentation](https://docs.python.org/3/) | Official Python documentation |
| [PEP 8 Style Guide](https://peps.python.org/pep-0008/) | Python coding conventions |
| [The Hitchhiker's Guide to Python](https://docs.python-guide.org/) | Best practices guide |
| [Python 3 Module of the Week](https://pymotw.com/3/) | In-depth coverage of Python standard library |

---