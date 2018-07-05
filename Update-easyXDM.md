## Update easyXDM

#### Install ant package

*For debian users:*
```bash
$ sudo apt-get install ant
```

*For mac users:*
```bash
$ brew install ant
```

*For more info check [ant wiki](http://wiki.apache.org/ant/FrontPage)*

---

#### Build easyXDM

*Run in your console the following commands*

```bash
$ echo "build.number=0" > ./node_modules/@bower_components/easyxdm/build.number
```

```bash
$ cd ./node_modules/@bower_components/easyxdm/ && ant
```

#### Update the new version of easyXDM in `./vendor`
```bash
$ cp ./node_modules/@bower_components/easyxdm/work/easyXDM{.min,}.js ./vendor
```

Commit the new version of easyXDM in `./vendor`