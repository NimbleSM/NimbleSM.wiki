Use SEACAS' decomp utility as follows:

Example for 2 ranks
```bash
$ cd test_folder
$ {seacas_path}/bin/decomp --processors 2 test_file.g
```

This will generate .g.2.x files

```
$ ls *.g
test_file.g
test_file.g.2.1
test_file.g.2.1
```