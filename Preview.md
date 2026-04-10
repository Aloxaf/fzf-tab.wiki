You can make full use of fzf's `--preview` option when using fzf-tab .
If you don't know what it is, please read [junegunn/fzf#preview-window](https://github.com/junegunn/fzf#preview-window) first.

An example:

```zsh
zstyle ':fzf-tab:complete:cd:*' fzf-preview 'eza -1 --color=always $realpath' # remember to use single quote here!!!
```

![图片](https://user-images.githubusercontent.com/17017672/97082413-07d23e80-163c-11eb-8743-9726dd2953d7.png)

## Variables

fzf-tab defines some variables for better previewing.

### `$desc`

This is the string fzf shows to you.

Example: `--accessed     use the accessed timestamp field`, `README.md`

### `$word`

This is the real string to be insert into your commandline.

For example, if the `$desc` is `--accessed     use the accessed timestamp field`, the `$word` is `--accessed`.

### `$group`

This is the description of the group which the `$word` belongs to.

For example, `--accessed` belongs to group named `[option]`, and `README.md` belongs to `[filename]`.

`README.md` belongs to `[filename]` to completing `eza`, but belongs to `[files]` when completing `ls`.

**NOTE:** To use this variable, please make sure you have set `zstyle ':completion:*:descriptions' format '[%d]'`.

### `$realpath`

If you are completing a path and want to access this path when previewing, then you should use `$realpath`.

For example, if you are completing directories in `/usr/`, `$word` will be something like `bin`, `lib`,
but `$realpath` will be `/usr/bin`, `/usr/lib`.

### `$words`

Any array of your current input.

## Preview gallery

**Note: if you don't want to spend time to write these configs by yourself, you can try [this zsh plugin](https://github.com/Freed-Wu/fzf-tab-source).**

Feel free to contribute your preview~

### [kill/ps] preview of full commandline arguments

![图片](https://user-images.githubusercontent.com/17017672/97082560-369ce480-163d-11eb-8193-f7729a4d238d.png)

```zsh
# give a preview of commandline arguments when completing `kill`
zstyle ':completion:*:*:*:*:processes' command "ps -u $USER -o pid,user,comm -w -w"
zstyle ':fzf-tab:complete:(kill|ps):argument-rest' fzf-preview \
  ''[[ $group == "[process ID]" ]] && ps --pid=$word -o cmd --no-headers -w -w'
zstyle ':fzf-tab:complete:(kill|ps):argument-rest' fzf-flags --preview-window=down:3:wrap
```


### show systemd unit status

![Screenshot from 2021-07-31 10-36-58](https://user-images.githubusercontent.com/32936898/127726973-7948d755-388a-434a-b4b6-02fb8bc1467d.png)

```zsh
zstyle ':fzf-tab:complete:systemctl-*:*' fzf-preview 'SYSTEMD_COLORS=1 systemctl status $word'
```

### show file contents

- directory: ![Screenshot from 2021-07-31 10-40-47](https://user-images.githubusercontent.com/32936898/127727119-3ae41ffe-3674-4672-9c13-eb3d39abb1b4.png)
- plain text: ![Screenshot from 2021-07-31 11-26-41](https://user-images.githubusercontent.com/32936898/127727346-9fbc6fa4-d8eb-47fa-a0f1-74b5ff130a35.png)
- image: ![Screenshot from 2021-07-31 10-43-06](https://user-images.githubusercontent.com/32936898/127727123-6330a1e3-b93b-45ad-bdec-22840540e833.png)
and more! (xls, xlsx, tar.gz, etc)

```zsh
zstyle ':fzf-tab:complete:*:*' fzf-preview 'less ${(Q)realpath}'
export LESSOPEN='|~/.lessfilter %s'
```

```sh
#! /usr/bin/env sh
# this is a example of .lessfilter, you can change it
mime=$(file -bL --mime-type "$1")
category=${mime%%/*}
kind=${mime##*/}
if [ -d "$1" ]; then
	eza --git -hl --color=always --icons "$1"
elif [ "$category" = image ]; then
	chafa "$1"
	exiftool "$1"
elif [ "$kind" = vnd.openxmlformats-officedocument.spreadsheetml.sheet ] || \
	[ "$kind" = vnd.ms-excel ]; then
	in2csv "$1" | xsv table | bat -ltsv --color=always
elif [ "$category" = text ]; then
	bat --color=always "$1"
else
	lesspipe.sh "$1" | bat --color=always
fi
# lesspipe.sh don't use eza, bat and chafa, it use ls and exiftool. so we create a lessfilter.
```
**NOTE:** To disable or override preview for command options and subcommands, use
```zsh
zstyle ':fzf-tab:complete:*:options' fzf-preview 
zstyle ':fzf-tab:complete:*:argument-1' fzf-preview
```

### environment variable

![Screenshot from 2021-07-31 11-38-47](https://user-images.githubusercontent.com/32936898/127727607-d891dfd0-c95a-45ab-85d5-04ebec802905.png)

```zsh
zstyle ':fzf-tab:complete:(-command-|-parameter-|-brace-parameter-|export|unset|expand):*' \
	fzf-preview 'echo ${(P)word}'
```

### git

![image](https://user-images.githubusercontent.com/32936898/127728907-eab6b2e8-46c1-4f10-ad2c-0cca35609249.png)

```zsh
# it is an example. you can change it
zstyle ':fzf-tab:complete:git-(add|diff|restore):*' fzf-preview \
	'git diff $word | delta'
zstyle ':fzf-tab:complete:git-log:*' fzf-preview \
	'git log --color=always $word'
zstyle ':fzf-tab:complete:git-help:*' fzf-preview \
	'git help $word | bat -plman --color=always'
zstyle ':fzf-tab:complete:git-show:*' fzf-preview \
	'case "$group" in
	"commit tag") git show --color=always $word ;;
	*) git show --color=always $word | delta ;;
	esac'
zstyle ':fzf-tab:complete:git-checkout:*' fzf-preview \
	'case "$group" in
	"modified file") git diff $word | delta ;;
	"recent commit object name") git show --color=always $word | delta ;;
	*) git log --color=always $word ;;
	esac'
```

Note: This doesn't work if you are using Homebrew's completion for git.

### Homebrew

```
zstyle ':fzf-tab:complete:brew-(install|uninstall|search|info):*-argument-rest' fzf-preview 'HOMEBREW_COLOR=1 brew info $word'
```

### tldr
```
   zstyle ':fzf-tab:complete:tldr:argument-1' fzf-preview 'tldr --color always $word'
```

### Commands

```
 zstyle ':fzf-tab:complete:-command-:*' fzf-preview \
  '(out=$(tldr --color always "$word") 2>/dev/null && echo $out) || (out=$(MANWIDTH=$FZF_PREVIEW_COLUMNS man "$word") 2>/dev/null && echo $out) || (out=$(which "$word") && echo $out) || echo "${(P)word}"'
```


### work with pinyin-completion

![image](https://user-images.githubusercontent.com/32936898/128212945-572ad2e1-677d-4426-85d8-46e690263c24.png)

Requirements:

In section [show-file-contents](#show-file-contents), we have known how to preview a file (directory, other file...)

and we should install <https://github.com/petronny/pinyin-completion>.

when we press <kbd>Ctrl</kbd><kbd>x</kbd>+<kbd>h</kbd>, we will see
```
❯ cd Desktop/dj
tags in context :completion::complete:cd::
    local-directories  (_cd)
tags in context :completion::user-expand:::
    all-expansions expansions original  (_user_expand _ftb__main_complete -ftb-complete)
```

just change `:completion::user-expand:*` to `:fzf-tab:user-expand:*`.

```zsh
zstyle ':fzf-tab:user-expand:*' fzf-preview 'less ${(Q)word}'
```

the `(Q)` unquote the word. if you don't do so, fzf-tab will execute `less '大家\ 0'`not `less '大家 0'`.

### Other tips

if you don't want to use any alias or you want to use the full path,
you will find the fzf-tab completion tag for man cannot work for `\man` and `/usr/bin/man`.

the method is change your zshrc to
```
# this is an example
zstyle ':fzf-tab:complete:(\\|)run-help:*' fzf-preview 'run-help $word'
zstyle ':fzf-tab:complete:(\\|*/|)man:*' fzf-preview 'man $word'
```

now, they can work, because `(\\|*/|)man` can match them.

<details>
<summary><strong>Putting it all together</strong></summary>
Uses kitty, eza, bat, hexyl and pdftoppm (from poppler).

```zsh
zstyle ':fzf-tab:complete:*:*' fzf-preview '
	# colors (use \033 instead of \e for awk)
	BLUE="\033[34m"
	OCHRE="\033[33m"
	ITALIC="\033[3m"
	RESET="\033[0m"

	# if $realpath is set, complete a path
	[[ -n $realpath ]] && group="[file]"

	case $group in
		"[file]")
			case $(file --mime-type --brief $realpath) in
				# example using the kitty terminal emulator to render images
				"inode/directory") eza -1al --git --group-directories-first --color=always --icons $realpath ;;
				"application/pdf") pdftoppm -singlefile -jpeg -jpegopt quality=50 $realpath |
						     kitten icat --clear --transfer-mode=stream --unicode-placeholder \
						       --place=${FZF_PREVIEW_COLUMNS}x${FZF_PREVIEW_LINES}@0x0 ;;
				*image*) kitty icat --clear --transfer-mode=stream --unicode-placeholder --stdin=no \
					         --place=${FZF_PREVIEW_COLUMNS}x${FZF_PREVIEW_LINES}@0x0 $realpath ;;
				*text*) bat --plain --color=always $realpath ;;
				*) hexyl --border=none --terminal-width=$FZF_PREVIEW_COLUMNS $realpath ;;
			esac
			;;
		"[parameter]")
			case $word in
				path|PATH)
					echo -e ${PATH//:/\\n}
					;;
				fpath|FPATH)
					echo ${(F)fpath}
					;;
				*)
					printenv $word
					;;
			esac
			;;
		"[external command]"|"[executable file]")
			(MANWIDTH=$FZF_PREVIEW_COLUMNS man $word 2>/dev/null | bat -plman --color=always) || \
				(out=which $word && echo $out) || \
				echo ${(P)word}
			;;
		"[shell function]")
			autoload +X $word
			which $word | bat --plain --language=zsh 
			;;
		"[alias]"|"[regular alias]")
			source .zshrc # or wherever your aliases are defined
			if [[ $aliases[$word] ]]; then
				out="$aliases[$word]"
			else
				# Support for https://github.com/olets/zsh-abbr
				# fpath+=("$HOME/.local/share/zsh/antidote//github.com/olets/zsh-abbr")
				# source "/path/to/plugin/olets/zsh-abbr/zsh-abbr.plugin.zsh"
				# out=$(abbr expand $word)
			fi
			if [[ -n $out ]]; then
				echo -en "$BLUE$word $OCHRE$ITALIC-> $RESET"
				echo $out | bat --plain --language=zsh
			fi
			;;
		"[process ID]")
				ps --pid=$word \
					-o pid= -o ppid= -o user= -o %cpu= -o %mem= -o etime= -o stat= -o cmd= -ww |
				awk -v OCHRE="$OCHRE" -v BLUE="$BLUE" -v RESET="$RESET" "{
					pid=\$1; ppid=\$2; user=\$3; cpu=\$4; mem=\$5; time=\$6; state=\$7
					\$1=\$2=\$3=\$4=\$5=\$6=\$7=\"\"
					sub(/^ +/, \"\")
					cmd=\$0

					printf \"%sCmd%s:   %s%s%s\n\",   OCHRE, RESET, BLUE, cmd, RESET
					printf \"%sCPU%s:   %s%s%s\n\",   OCHRE, RESET, BLUE, cpu, RESET
					printf \"%sMEM%s:   %s%s%s\n\",   OCHRE, RESET, BLUE, mem, RESET
					printf \"%sTime%s:  %s%s%s\n\",   OCHRE, RESET, BLUE, time, RESET
					printf \"%sState%s: %s%s%s\n\",   OCHRE, RESET, BLUE, state, RESET
					printf \"%sPID%s:   %s%s%s\n\",   OCHRE, RESET, BLUE, pid, RESET
					printf \"%sPPID%s:  %s%s%s\n\",   OCHRE, RESET, BLUE, ppid, RESET
					printf \"%sUser%s:  %s%s%s\n\",   OCHRE, RESET, BLUE, user, RESET
				}"
			;;
		*"unit]")
			SYSTEMD_COLORS=1 systemctl status $word
			;;
		*)
			echo ${group:1:-1}
			;;
	esac'
```

</details>