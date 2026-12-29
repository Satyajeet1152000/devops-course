# 5. Editing Files with Vim or Nano

Servers usually have no VS Code and no desktop. Files are edited inside the terminal.

- **Nano** is simple, and its shortcuts are shown on the screen.
- **Vim** takes practice, but it (or the smaller `vi`) is found on most Linux servers.

Learn Nano for quick edits, and enough Vim to edit, save and exit.

```bash
sudo apt install -y nano vim
```

## Nano

```bash
mkdir -p ~/edit-demo && cd ~/edit-demo
nano app.env
```

Type this text:

```text
PORT=3000
MODE=development
```

Then save and exit:

1. `Ctrl+O` to save
2. `Enter` to confirm the name
3. `Ctrl+X` to exit

| Keys | Action |
| --- | --- |
| `Ctrl+O` | Save |
| `Ctrl+X` | Exit |
| `Ctrl+W` | Search |
| `Ctrl+K` | Cut the line |
| `Ctrl+U` | Paste |
| `Ctrl+\` | Find and replace |

At the bottom of the screen, `^` means `Ctrl`, so `^X` is `Ctrl+X`.

## Vim

Vim has **modes**, and this is what confuses most people at first. When it opens, the keys are commands, not text.

```text
              press i
  NORMAL  ───────────────→  INSERT
 (commands) ←─────────────  (typing)
     │         press Esc
     │ press :
     ↓
  COMMAND LINE   :w  :q  :wq
```

### First edit

```bash
vim app.env
```

1. Press `i`. The bottom of the screen shows `-- INSERT --`.
2. Change `development` to `production`.
3. Press `Esc`.
4. Type `:wq` and press `Enter`.

Check it:

```bash
cat app.env
```

```text
PORT=3000
MODE=production
```

### Save and exit

| Command | Action |
| --- | --- |
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit **without** saving |

**Stuck in Vim?** Press `Esc`, type `:q!` and press `Enter`. The file stays as it was.

### Commands worth remembering

Press `Esc` first, so that Vim is in normal mode.

| Keys | Action |
| --- | --- |
| `dd` | Delete the line |
| `yy` | Copy the line |
| `p` | Paste below |
| `u` | Undo |
| `Ctrl+R` | Redo |
| `gg` | Go to the first line |
| `G` | Go to the last line |
| `/PORT` | Search for "PORT" (`n` for the next match) |
| `:set number` | Show line numbers |
| `:42` | Go to line 42 |
| `:%s/3000/8080/g` | Replace every `3000` with `8080` |

`:42` is useful when an error message says *"syntax error on line 42"*.

## Edit a system file safely

One mistake in a settings file can stop a service. Use the same five steps every time:

```bash
# 1. Install the service used in this example
sudo apt install -y nginx

# 2. Make a copy
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak

# 3. Edit
sudo nano /etc/nginx/nginx.conf

# 4. Test the file before using it
sudo nginx -t

# 5. Reload only if the test passed
sudo systemctl reload nginx
```

**Try a mistake:** in step 3, delete one `;` and save. `sudo nginx -t` then reports the file and the line of the problem. Nginx is still running with the old settings, because it was not reloaded.

Restore the copy:

```bash
sudo cp /etc/nginx/nginx.conf.bak /etc/nginx/nginx.conf
sudo nginx -t
```

The result should say `syntax is ok` and `test is successful`.

## Edit without opening an editor

Scripts cannot press keys, so they use `sed`:

```bash
cd ~/edit-demo
sed 's/3000/8080/' app.env          # only shows the result
sed -i.bak 's/3000/8080/' app.env   # changes the file, keeps app.env.bak
diff app.env.bak app.env
```

```text
1c1
< PORT=3000
---
> PORT=8080
```

## Common problems

| Problem | Reason | Fix |
| --- | --- | --- |
| Typing in Vim does strange things | Normal mode is active | `Esc`, `u` to undo, then `i` to type |
| `E45: 'readonly' option is set` | The file needs `sudo` | `:q!`, then open it with `sudo vim` |
| `E325: ATTENTION` swap file | The file is open elsewhere, or Vim closed badly | Press `q`, then check for another open Vim |
| The screen freezes after `Ctrl+S` | The terminal paused its output | Press `Ctrl+Q` |

## Practice

1. In Vim, create `servers.txt` with `web1`, `web2` and `db1` on separate lines.
2. Copy the `web2` line and change the copy to `web3`, using `yy` and `p`.
3. Replace every `web` with `app` using one command.
4. Delete the `db1` line, undo it, then save and quit.
5. Run `vimtutor`. It is a guided lesson of about 30 minutes that comes with Vim.

<details>
<summary>Answer for 3</summary>

`:%s/web/app/g`

</details>

## Summary

- Nano: `Ctrl+O` saves and `Ctrl+X` exits.
- Vim: `i` to type, `Esc` to stop typing, `:wq` to save, `:q!` to leave without saving.
- For system files: copy, edit, test, then reload.

**Next:** [Bash Basics](06-bash-basics.md)
