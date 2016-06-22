There are two primary ways in which you can install **Statik**.

## Installation in a Virtual Environment
This is generally the recommended way of installing Python software, because it allows you to easily install multiple different versions of the same packages, with different (incompatible) versions of Python, all running simultaneously without interfering with each other.

Firstly, [install `virtualenv` on your operating system](https://virtualenv.pypa.io/en/stable/installation/).

```bash
> cd /path/to/your/desired/virtualenv/folder

# Create the virtual environment, but explicitly specify to use Python 3
> virtualenv -p python3 .

# Activate the virtual environment
> source bin/activate

# Upgrade PIP
> pip install --upgrade pip

# Install Statik
> pip install statik

# Check that it's installed properly
> statik --help
```
