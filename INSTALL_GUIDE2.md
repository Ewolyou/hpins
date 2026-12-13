**System-wide Install:**
```sh
sudo mv hpins /usr/local/bin/hpins
```
**Local Install (per-user):**
```sh
mv hpins ~/.local/bin/hpins
```
Both assume that the compiled HPINS binary is in your current working directory.
If you don't have `~/.local/bin/`, you can create it with:
```sh
mkdir -p ~/.local/bin
```
Check if `~/.local/bin/` and `/usr/local/bin/` is in your `PATH`:
```sh
echo "$PATH" | tr ':' '\n'
```
If you can see `/home/<your_username>/.local/bin` and `/usr/local/bin`, then you have installed HPINS!
If you can't see them, you should add it to `~/.bashrc` or `~/.zshrc` (local, per-user):

If only `~/.local/bin` is missing:

**Bash:**
```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
**Zsh:**
```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```
If `/usr/local/bin` is also missing (or only this missing), then (also) run:

**Bash:**
```sh
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
**Zsh:**
```sh
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```
Once it's installed successfully, you can just type `hpins` and it should work. After that, the program should help you with using it correctly.
