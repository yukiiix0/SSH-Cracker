# SSH Cracker

A simple Python script to perform SSH brute force attacks using Paramiko. Supports single or multiple usernames, password lists, and custom SSH ports.

---

## Features

- Supports username list (`-U`) or single username (`-u`)
- Uses password list (`-P`) for brute forcing
- Supports custom SSH port (`-p`), default is 22
- Colored console output for status feedback
- Writes successful credentials to `credentials.txt`

---

## Requirements

- Python 3.6+
- Paramiko
- Colorama

Install dependencies using:

```
pip install paramiko colorama
```

---

## Usage

### Single username brute force

```
python ssh_brute.py <host> -u <username> -P <passlist.txt>
```

### Multiple usernames brute force

```
python ssh_brute.py <host> -U <userlist.txt> -P <passlist.txt>
```
---

## License

This project is licensed under the MIT License.

---
