# go-idforge Code Documentation

Welcome to the go-idforge library! This document will guide you through the basic usage of the library and explain how to generate unique IDs in your Go projects.

## Installation

First, make sure you have Go installed on your machine. Then, open your terminal and run the following command to install the go-idforge library:

```
go get github.com/mrityunjay-vashisth/go-idforge
```

## Generating IDs

To generate IDs using go-idforge, you need to import the library in your Go code:

```go
import "github.com/mrityunjay-vashisth/go-idforge/pkg/idforge"
```

### Basic ID Generation

To generate a basic ID with the default settings, you can use the `Generate` function:

```go
id := idforge.Generate()
fmt.Println(id)
```

This will generate a random ID and print it to the console.

### Custom ID Generation

If you want to customize the ID generation, you can create a custom generator using the `New` function:

```go
customGen := idforge.New(
    idforge.WithAlphabet("0123456789ABCDEF"),
    idforge.WithSize(8),
)
customID := customGen.MustGenerate()
fmt.Println(customID)
```

In this example, we create a custom generator with a specific alphabet (`0123456789ABCDEF`) and a size of 8 characters. We then generate a custom ID using the `MustGenerate` function and print it.

### Extended ID Generation

For more advanced ID generation, you can use the extended generator:

```go
extendedGen := idforge.NewExtendedGenerator(
    idforge.WithCustomAlphabet("0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"),
    func(cfg *idforge.GeneratorConfig) {
        cfg.Size = 16
        cfg.UniquenessPressure = 0.99
    },
)

id, err := extendedGen.Generate(context.Background())
if err != nil {
    fmt.Println("Failed to generate ID:", err)
    return
}
fmt.Println("Generated ID:", id)
```

The extended generator allows you to set various options, such as the alphabet, size, and uniqueness pressure. You can generate an ID using the `Generate` function, which returns the generated ID and any error that occurred.

## Validation

go-idforge also provides functions to validate IDs:

```go
validator := idforge.NewIDValidator(
    idforge.WithMinLength(8),
    idforge.WithMaxLength(16),
    idforge.AddForbiddenPattern(`[^a-zA-Z0-9]`),
)

id := "abc123"
err := validator.Validate(id)
if err != nil {
    fmt.Println("Validation failed:", err)
} else {
    fmt.Println("Validation passed")
}
```

In this example, we create a validator with a minimum length of 8, a maximum length of 16, and a forbidden pattern that disallows non-alphanumeric characters. We then validate an ID using the `Validate` function, which returns an error if the validation fails.

## Conclusion

That's it! You now know the basics of using the go-idforge library to generate and validate unique IDs in your Go projects. Feel free to explore more advanced features and customization options provided by the library.

If you have any questions or need further assistance, don't hesitate to reach out to the project maintainers or consult the library's documentation.

Happy coding!