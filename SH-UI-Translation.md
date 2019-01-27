# Help translating the Shell-UI to different languages

The Shell-UI consists of some `*.sh` files, whereat some of them contains the variables
with the user interface text snippets. The name of these files follow a naming schema,
so that it's quite easy to add new languages. As soon as such a new language file is
existing, the Shell-UI itself finds it and you can choose this language.

(ToDo: Store the choosen language for subsequent starts of the Shell-UI)

## Translating file content
The language files contain so called *key-value-pairs* like the following examples:

```
TITLE_BACK=" Spectrecoin Bash RPC Wallet Interface (${VERSION}) "
TEXT_WALLET_IS_UNLOCKED="\Z4unlocked\Zn"
```

On the left side of the "=" is the *key*. The *key* is used from all the other parts of
the Shell-UI to reference the content, which should be shown on the user interface. The
*key* **must not** be modified at all!

The translation task is to replace the part on the right side of the "=", the
*value*. The *value* is the text snippet, which is shown to the user.

As you see, there are some special characters:
* The first one is `${...}`, in the exampe above `${VERSION}`. These values will be
  replaced by the Shell-UI logic and so they must stay in the *value*. Changing their
  position on the *value* is of course no problem.
* 2nd type of special characters are `\Z<number>` and `\Zn`. These two snippets must
  always stay together and their functionality is to modify how the text in between the
  markers looks like. So with `\Z4` the following text will be blue and with `\Zn`
  the colorization will be reset back to default (black).

## Hints
The Shell-UI is not fully responsive. Some parts of the dialogs try to adapt the used
shell size, which is measured in characters but there are still fixed sizes, especially
for the displayed dialogs. So try to keep the translations as short as possible.

In general the default shell size of 80x24 is too small and not really usable, so as
bigger your terminal window is, than better.

Another point is the used encoding. There might always be issues with the used file
encoding vs. the used terminal settings. Actually the files are stored in UTF-8 but the
solution with the fewest problems is the absence of special characters. So if possible,
try to prevent them.

## Translate directly via Git (preferred way!)
It would be the easiest way to improve the translations directly on Git. To go this way,
you need to perform the following steps:

1. If not already existing, create a GitHub account
2. Fork the Git repository [spectrecoin-sh-rpc-ui](https://github.com/spectrecoin/spectrecoin-sh-rpc-ui)
3. Translate with one of the following methods:
   1. Improve existing translation files by modifying the files with the naming
      schema `include/ui_content_<language>.sh`. The part `<language>` contains
      a standard short name like `en` for english or `de` for german.
   2. Add new translations by copying an existing language file following the same
      naming schema as mentioned before: `include/ui_content_<language>.sh`, whereas
      the part `<language>` must be replaced with the short name of the language
      like `fr` for french.
4. Add the changes to the Git index with `git add include/ui_content_<language>.sh`
5. Commit with `git commit -m "Added/improved translation for <language>`
6. Push changes with `git push`

If you're finished, you should open an pull request to the upstream repository
[spectrecoin-sh-rpc-ui](https://github.com/spectrecoin/spectrecoin-sh-rpc-ui).
We can prove the pull request and if there are no issues, your work will be integrated.

## Translate manually
If you're not familiar with Git, you can just use the manual way:
1. Download an existing translation file like
   1. [ui_content_de.sh](https://raw.githubusercontent.com/spectrecoin/spectrecoin-sh-rpc-ui/improvements/include/ui_content_en.sh)
   1. [ui_content_en.sh](https://raw.githubusercontent.com/spectrecoin/spectrecoin-sh-rpc-ui/improvements/include/ui_content_en.sh)
2. Copy it with a new name according to the new language, i. e. `ui_content_cz.sh` for a
   czech version.
3. Translate the values into your choosen language.
4. Come to our [Discord](https://discord.gg/4wRmGQs) to get in touch with the team for
   further steps.
