You can add changelog entries by using the following template in the body of your pull request:

```
:cl: name
prefix: text
prefix: text
prefix: text
/:cl:
```

If you omit `name`, your Github username will be used instead.

Multiple blocks can be entered, to logically split changes up or to credit multiple authors.
Once your PR is merged, a bot will automatically generate the changelog for you.

Valid prefixes are:
- ![rscadd](https://github.com/tgstation/-tg-station/blob/master/html/tick-circle.png) `add` (or `rscadd`)
- ![rscdel](https://github.com/tgstation/-tg-station/blob/master/html/cross-circle.png) `del` (or `rscdel`)
- ![bugfix](https://github.com/tgstation/-tg-station/blob/master/html/bug-minus.png) `fix` (or `fixs` or `bugfix`)
- ![wip](https://github.com/tgstation/-tg-station/blob/master/html/hard-hat-exclamation.png) `wip`
- ![tweak](https://github.com/tgstation/-tg-station/blob/master/html/wrench-screwdriver.png) `tweak`
- ![soundadd](https://github.com/tgstation/-tg-station/blob/master/html/music-plus.png) `soundadd`
- ![sounddel](https://github.com/tgstation/-tg-station/blob/master/html/music-minus.png) `sounddel`
- ![imageadd](https://github.com/tgstation/-tg-station/blob/master/html/image-plus.png) `imageadd`
- ![imagedel](https://github.com/tgstation/-tg-station/blob/master/html/image-minus.png) `imagedel`
- ![spellcheck](https://github.com/tgstation/-tg-station/blob/master/html/spell-check.png) `spellcheck`
- ![experiment](https://github.com/tgstation/-tg-station/blob/master/html/burn-exclamation.png) `experiment`
