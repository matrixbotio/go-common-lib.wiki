# General description
TBD

# Usage
TBD

## Define different log level for specific part of the application

When starting an app define environment variables:

`LOG_LEVEL_PACKAGENAME` - to define specific log level for the package
`LOG_LEVEL_PACKAGENAME_FUNCTIONNAME` - to define specific log level for the function

`PACKAGENAME` can be defined by module path. Without hyphens.
For example, there is a library that uses the logger

```go
module github.com/matrixbotio/rmqworker-lib
```

Then the parameter for this library will be: `LOG_LEVEL_RMQWORKERLIB`
