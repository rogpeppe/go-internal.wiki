This is an incomplete list of projects/packages using [`testscript`](https://godoc.org/github.com/rogpeppe/go-internal/testscript), designed to help showcase where and how you might also use `testscript`.

For each we list:

* the `_test.go` file that is the "bootstrap"
* the directory that contains the `testscript` scripts

Please feel free to add to this list following the same pattern:

* [`github.com/rogpeppe/go-internal/...`](https://github.com/rogpeppe/go-internal) (this project):
  * `cmd/testscript` (note this is the `testscript` command!): [bootstrap](https://github.com/rogpeppe/go-internal/blob/master/cmd/testscript/main_test.go) • [scripts](https://github.com/rogpeppe/go-internal/tree/master/cmd/testscript/testdata)
  * `cmd/txtar-addmod`: [bootstrap](https://github.com/rogpeppe/go-internal/blob/master/cmd/txtar-addmod/script_test.go) • [scripts](https://github.com/rogpeppe/go-internal/tree/master/cmd/txtar-addmod/testdata)
  * `cmd/txtar-c`: [bootstrap](https://github.com/rogpeppe/go-internal/blob/master/cmd/txtar-c/script_test.go) • [scripts](https://github.com/rogpeppe/go-internal/tree/master/cmd/txtar-c/testdata)
  * `cmd/txtar-x`: [bootstrap](https://github.com/rogpeppe/go-internal/blob/master/cmd/txtar-x/extract_test.go) • [scripts](https://github.com/rogpeppe/go-internal/tree/master/cmd/txtar-x/testdata)
  * `goproxytest`: [bootstrap](https://github.com/rogpeppe/go-internal/blob/master/goproxytest/proxy_test.go) • [scripts](https://github.com/rogpeppe/go-internal/tree/master/goproxytest/testdata)
  * `gotooltest`: [bootstrap](https://github.com/rogpeppe/go-internal/blob/master/gotooltest/script_test.go) • [scripts](https://github.com/rogpeppe/go-internal/tree/master/gotooltest/testdata)
* [`github.com/rogpeppe/gohack`](https://github.com/rogpeppe/gohack): [bootstrap](https://github.com/rogpeppe/gohack/blob/master/script_test.go) • [scripts](https://github.com/rogpeppe/gohack/tree/master/testdata)
* [`github.com/myitcv/gobin`](https://github.com/myitcv/gobin): [bootstrap](https://github.com/myitcv/gobin/blob/master/script_test.go) • [scripts](https://github.com/myitcv/gobin/tree/master/testdata)
* [`github.com/myitcv/gopherjs`](https://github.com/myitcv/gopherjs): [bootstrap](https://github.com/myitcv/gopherjs/blob/master/script_test.go) • [scripts](https://github.com/myitcv/gopherjs/tree/master/testdata)
* [`github.com/govim/govim`](https://github.com/govim/govim): [bootstrap](https://github.com/govim/govim/blob/6236474c3ac70b34dfee8591a8f35215210fe17d/cmd/govim/main_test.go#L49) • [scripts](https://github.com/govim/govim/tree/master/cmd/govim/testdata)
* [`github.com/twpayne/chezmoi`](https://github.com/twpayne/chezmoi): [bootstrap](https://github.com/twpayne/chezmoi/blob/master/main_test.go) • [scripts](https://github.com/twpayne/chezmoi/tree/master/testdata/scripts)