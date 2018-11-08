# how to maintenance for pulling from upstream.

in local...

## clone 

at first clone from yours repository.

```
$ git clone yourname/hoge.git
```

## cd to repository

```
$ cd hoge
```

## add upstream to repository that you forked from.

```
$ git remote add upstream git://github.com/hoge/hoge.git
```

and, fetch it if you need.

```
$ git fetch upstream
```

## merge upstream to there

```
$ git merge upstream/master
```

## push repository to yours

```
$ git push
```