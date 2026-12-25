# How to help

The source code of TickShield is not public, but you can still help.

## Report a problem

Use the forms in [Issues](../../issues/new/choose). Before you write:

1. Update to the newest version and try it again.
2. Look whether someone has already reported it.
3. For a wrongly reported player, add the lines from `plugins/TickShield/logs/players/<nick>.log`.

Write one problem per issue, in English or Czech.

## Translate TickShield

1. Copy `plugins/TickShield/lang/en.yml` and rename it, for example to `fr.yml`.
2. Translate the texts. Keep words in brackets such as `<player>` or `<primary>` as they are.
3. Set `language: fr` in `config.yml` and run `/tickshield reload` to try it.
4. Send the file in an issue. If it is good, it will be part of the next version.
