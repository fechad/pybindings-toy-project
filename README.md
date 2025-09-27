# Guide for the tutorial
## Prerequisites
### Install g++ compiler
```
sudo apt-get install g++
```

### Install cmake
```
sudo apt install cmake
```

### Install pybind
Option 1 (recommended):
```
git submodule add https://github.com/pybind/pybind11.git pybind11
```

Option 2: 
```
git clone https://github.com/pybind/pybind11.git

```

### To run
```
# Clean the build directory
rm -rf build/
# Then try installing again
pip install .
```

Run the python test script:
```
python test.py
```