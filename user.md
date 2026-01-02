### `useradd` in Linux (quick guide)

**Purpose:** Create a new user account.

---

### Basic syntax

```bash
useradd [options] username
```

---

### Common examples



**Specify shell**

```bash
sudo useradd -m -s /bin/bash chaitanya
```

**Add user to a group**

```bash
sudo useradd -m -G sudo,developers chaitanya
```


**Set UID and GID**

```bash
sudo useradd -u 1050 -g 1050 chaitanya
```

---

### Verify user

```bash
id chaitanya
ls /home/chaitanya
```

---

### Related commands

* `userdel chaitanya` → delete user
* `userdel -r chaitanya` → delete user + home
* `usermod` → modify existing user

If you want, I can share **best-practice flags** for servers (sudo access, expiry, password policy).
