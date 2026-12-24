# safron

Quick-and-dirty static file web server, which you can obtain from
[the releases page](https://github.com/ripta/safron/releases), or
build it yourself:

```
  $ brew install go
  $ go install github.com/ripta/safron@latest
```

By default, it make the current working directory available on port 8080. More
options are available through `-h`.

Example:

```
  $ pwd
  /Users/rpasay/Public
  $ safron
  time=2026-12-23T14:56:24.929-08:00 level=INFO msg="Safron version" version=v0.0.0-20251217083902-4c574fc50a27 type=banner
  time=2026-12-23T14:56:24.930-08:00 level=INFO msg=Listening address=http://0.0.0.0:8080 type=banner
  time=2026-12-23T14:56:24.930-08:00 level=INFO msg=Serving path=/Users/rpasay/Public type=banner
```
