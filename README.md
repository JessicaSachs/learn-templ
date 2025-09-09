# Learning Templ

## Getting Started

The application lives inside of the `hello-world` directory - more examples will be added later.

```sh
gh repo clone mathematiCode/learn-templ
cd hello-world
```

### Generating templates

The Hello World example uses [Templ](https://templ.guide/) to generate the html files.

```sh
templ generate # Execute this within the `/hello-world` directory
```

### Executing the application

Once the go files are generated, run all of the go files within the directory.

This will serve all of the generated html on port 3000 at [http://localhost:3000](http://localhost:3000).

```sh
go run *.go
```

### Developing the application

There is currently no hot reloading. To make changes to the html, you will have to

1. Kill the process running on on port 3000

  ```sh
  kill $(lsof -t -i:3000)
  ```

2. Rerun `templ generate`

  ```sh
  templ generate
  ```

3. Restart the application with the new templates

  ```sh
  go run *.go
  ```
