Basic usage
-----------

To create a hello world window, just call `BigBashView` as follows:
```bash
$ ./bigbashview.py 'execute$echo Hello World!'
```

<img src="https://github.com/thor27/bigbashview/blob/python3/demos/documentation_images/hello01.png" />

To create a more fancy hello world, you coud try to create a script and call it, as follows:
```bash
$ vim hello.sh
```

```bash
#!/bin/bash
echo "
<html>
  <head>
    <title>Hello World at `BigBashView` 3</title>
  </head>
  <body>
    <h1>Hello $USER!</h1>
    <p>`date`</p>
  </body>
</html>
"
```

```bash
$chmod +x hello.sh
$./bigbashview.py 'execute$hello.sh'
```

<img src="" />
