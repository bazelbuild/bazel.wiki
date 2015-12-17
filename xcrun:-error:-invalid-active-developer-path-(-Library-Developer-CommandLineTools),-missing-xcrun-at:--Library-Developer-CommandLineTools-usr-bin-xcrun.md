After upgrading to El Capitan, OS X gave me the following error when I ran `./compile.sh`:

```
xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun
```

According to [this page](https://ohthehugemanatee.org/blog/2015/10/01/how-i-got-el-capitain-working-with-my-developer-tools/), I needed to run:

```
$ xcode-select --install
```

Which worked.