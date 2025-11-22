# Bash Alias Modular Setup

## Step 1: Create directory for custom alias files
```bash
mkdir -p ~/.bash_aliases.d
```
## Step 2: Step 2: Create your alias files

### Docker aliases
##### Docker aliases file

```bash
vim ~/.bash_aliases.d/alias_docker
```

#### Add your aliases:

```bash
alias dp='docker ps'
alias dcb='docker compose build --no-cache'
alias dcu='docker compose up -d'
alias dcd='docker compose down'
```
Save & exit.

#### System aliases file
```bash
vim ~/.bash_aliases.d/alias_system
```
#### Add your system aliases:

```
alias ff='fastfetch'
```
Save & exit.

## Step 3: Make your .bashrc automatically import all files in that directory

```bash
vim ~/.bashrc
```
#### Add this at the bottom:

```bash
# Load custom alias files
if [ -d "$HOME/.bash_aliases.d" ]; then
    for file in "$HOME/.bash_aliases.d"/*; do
        [ -f "$file" ] && source "$file"
    done
fi
```
Save & exit.

## Step 4: Reload bashrc

```bash
source ~/.bashrc
```

# 🎉 Done, you are good to go :) !
