# Changelog

[Native releases](https://github.com/meta-engine/metaengine-graphql-go-nethttp/releases)

## [1.1.0]

Recursive selections can produce smaller reference types. Generated clients distinguish omitted arguments from null and zero. Nullable subscription events use pointers. The output follows `gofmt`.

**Migration** Use keyed struct literals for generated models. Check `ok` in `event, ok := <-events` before handling a nil event. Use a generated `WithVariables` method to let the server supply defaults.

[Generator 2.0.1](https://www.nuget.org/packages/MetaEngine.Go.GraphQL.NetHttp/2.0.1)
