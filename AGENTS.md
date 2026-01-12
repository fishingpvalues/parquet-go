# parquet-go Agent Guidelines

This file contains build commands, testing procedures, and code style guidelines for agents working in this repository.

## Build, Lint, and Test Commands

### Build
```bash
go build ./...
```

### Format Code
```bash
make format
# Or manually:
go fmt ./...
go tool -modfile go.tools.mod modernize -fix -test ./...
```

### Run All Tests
```bash
make test
# Or:
go test -v -trimpath -race -cover -tags= ./...
```

### Run Single Test
```bash
go test -v -trimpath -race -cover -tags= ./... -run TestSpecificName
```

### Run Tests for Specific Package
```bash
go test -v -trimpath -race -cover -tags= ./path/to/package
```

### Run Benchmarks
```bash
go test -trimpath -short -tags= -run '^$' -bench . -benchtime 1x ./...
```

## Code Style Guidelines

### Imports
- Standard library imports first, sorted alphabetically
- Third-party imports grouped by base path, sorted alphabetically
- No blank line between groups in this codebase
- All imports should be used (no unused imports)

```go
import (
	"bufio"
	"bytes"
	"fmt"
	"io"
	"reflect"

	"github.com/google/uuid"
	"github.com/parquet-go/parquet-go/encoding"
	"github.com/parquet-go/parquet-go/format"
	"github.com/parquet-go/parquet-go/internal/memory"
)
```

### Naming Conventions
- **Types**: PascalCase (e.g., `GenericWriter`, `Column`, `Value`, `Type`)
- **Functions**: PascalCase for exported, camelCase for unexported
- **Variables**: camelCase
- **Constants**: PascalCase for exported, camelCase for unexported
- **Interfaces**: Descriptive names ending with the interface purpose if needed (e.g., `ValueReader`, `ValueWriter`, `PageReader`)

### Types and Generics
- Use generics for type-safe APIs (e.g., `GenericWriter[T]`, `GenericReader[T]`)
- Type parameter T should be used for generic types
- Generic types wrap non-generic implementations for reuse

### Error Handling
- Functions that can fail return `(T, error)` or `(T1, T2, ..., error)`
- Always handle errors, never ignore them
- Wrap errors with context using `fmt.Errorf("...: %w", err)`
- Use panic only for truly unrecoverable conditions (e.g., invalid configuration)
- Error values should not be wrapped in nil checks

### Structs and Fields
- Exported structs use PascalCase for field names
- Unexported fields use lowercase (unexported in Go)
- Initialize structs with field names for clarity
- Use struct tags for configuration (e.g., `parquet:"name"`)

### Interface Design
- Keep interfaces small and focused
- Methods should be clearly documented with full sentences
- Return multiple values where appropriate (values + error)
- Interface methods should be intuitive and follow Go conventions
- Common patterns: `Read()`, `Write()`, `Close()`, `Type()`, `Size()`

### Comments and Documentation
- Exported types and functions must have comments
- Comments should explain what, not how (unless it's non-obvious)
- Use complete sentences with proper punctuation
- Document behavior, constraints, and usage patterns
- Multi-line comments for complex types explaining benefits and trade-offs

### Testing
- Test functions: `func Test[Feature](t *testing.T)`
- Benchmark functions: `func Benchmark[Feature](b *testing.B)`
- Test file names: `filename_test.go` in the same package
- Use table-driven tests for multiple test cases
- Tests should use the package being tested (not sub-packages) where possible
- Tests should be comprehensive and cover edge cases

### Code Organization
- Group related functionality in the same file
- Separate concerns: reading, writing, types, values, buffers, etc.
- Use internal packages for implementation details not exported
- Platform-specific code: `_amd64.go`, `_purego.go`, `_le.go`, `_be.go` suffixes
- Test files separate from implementation

### Constants and Magic Numbers
- Use named constants instead of magic numbers
- Group related constants in a const block
- Comment constants that aren't self-explanatory

### Functions
- Keep functions focused and reasonably sized
- Prefer multiple small functions over one large one
- Use closure-based function types where appropriate (e.g., `ValueReaderFunc`)
- Use type parameters for generic functions following Go 1.18+ patterns

### Slices and Arrays
- Use slices for dynamic collections
- Use arrays for fixed-size collections
- Pre-allocate slices with known capacity when possible
- Use `make([]T, 0, capacity)` to avoid reallocations

### Error Messages
- Error messages should be descriptive and context-aware
- Use lowercase letters for error messages (except proper nouns)
- Include relevant context values in error messages

### Concurrency
- Document which types are safe for concurrent use
- Use `sync` package primitives for synchronization
- Consider `atomic` operations for simple counters
- Mark thread-safe methods with "safe to call concurrently" in comments

### Performance
- Avoid allocations in hot paths
- Use value types for small structs
- Use pointer types for large structs or when mutability is needed
- Leverage generics to avoid interface{} allocations
- Use unsafe package only when absolutely necessary and well-documented

### Go Version
- Requires Go 1.22 or later
- Uses modern Go features (generics, type inference, etc.)
- Follows idiomatic Go patterns from the Go community
