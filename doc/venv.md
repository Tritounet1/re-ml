# Create and manipulate a virtual environment in Python

## With `venv`

```bash
python3 -m venv my_env
```

### Activate the environment

```bash
source my_env/bin/activate
```

### Desactivate the environment

```bash
deactivate
```

## With `virtualenv`

### Install virtualenv

```bash
pip3 install virtualenv
```

### Create a virtual environment

```bash
virtualenv mon_env
```

### Activate and desactivate the virtual environment

```bash
source mon_env/bin/activate

deactivate
```

### Install a package in the virtual environment

```bash
pip install numpy pandas requests
```

### Save the dependancies

```bash
pip freeze > requirements.txt
```

### Install from requirements.txt

```bash
pip install -r requirements.txt
```
