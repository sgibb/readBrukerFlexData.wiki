The *fid* file stores the intensity/count values as 4-byte `integer`s.

For a first investigation you could use the unix commandline tool `od`:

```bash
od -An -i -v -w4 fid | less
```

To import the *fid* file into R:

```s
con <- file("fid", "rb")
intensity <- readBin(con, integer(), n=file.info("fid")$size/4, size=4)
close(con)
```

See also:
 - [readFidFile-functions.R](https://github.com/sgibb/readBrukerFlexData/blob/master/R/readFidFile-functions.R)