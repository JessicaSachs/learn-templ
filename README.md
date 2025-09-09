# Learning Templ

First, cd into hello-world. <br/> From there, convert the templ files into go code with `templ generate` <br/>

Once the go files are generated, run `go run *.go` which runs all of the go files. <br/>

This will serve all of the generated html on port 3000.

To make changes to the html, you will have to

1. Kill the process running on on port 3000
2. Rerun `templ generate`
3. Rerun ` go run *.go`
