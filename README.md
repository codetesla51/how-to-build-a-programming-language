# Complete Guide to Building Programming Languages

## Table of Contents

1. [Overview: Language Implementation Approaches](#overview)
2. [The Compilation Pipeline](#pipeline)
3. [Phase 1: Lexical Analysis (Lexer)](#lexer)
4. [Phase 2: Parsing](#parser)
5. [Phase 3: Semantic Analysis](#semantic)
6. [Phase 4: Code Generation](#codegen)
7. [Execution Models](#execution)
   - [Interpreters](#interpreters)
   - [Virtual Machines (VM)](#vm)
   - [Just-In-Time (JIT) Compilation](#jit)
   - [Ahead-of-Time (AOT) Compilation](#aot)
8. [Using LLVM](#llvm)
9. [Building Your First Language](#first-lang)
10. [Performance Comparison](#performance)

---

## Overview: Language Implementation Approaches {#overview}

When you write code in any programming language, that code needs to eventually become instructions that a computer can execute. There are several ways to achieve this, each with different tradeoffs.

### The Four Main Approaches

**1. Tree-Walking Interpreter**
- Directly executes the Abstract Syntax Tree (AST)
- Simplest to implement
- Slowest execution speed
- Examples: Early Ruby, basic Lisp implementations

**2. Bytecode Virtual Machine**
- Compiles to intermediate bytecode
- VM interprets bytecode at runtime
- Moderate complexity and speed
- Examples: Python (CPython), Java (without JIT), Lua

**3. Just-In-Time (JIT) Compiler**
- Starts as bytecode/interpreted
- Compiles hot code paths to native during execution
- Complex to implement, fast execution
- Examples: JavaScript (V8), Java (HotSpot), PyPy

**4. Ahead-of-Time (AOT) Compiler**
- Compiles directly to native machine code
- Fast execution, slower compilation
- Examples: C, C++, Go, Rust

### Speed Hierarchy (Slowest to Fastest)

```
Tree-Walking Interpreter:  10-100x slower than native
Bytecode VM:              5-50x slower than native
JIT Compiled:             1-5x slower than native (can match native)
AOT Compiled:             Baseline (1x)
```

---

## The Compilation Pipeline {#pipeline}

Regardless of which approach you choose, all language implementations follow a similar initial pipeline:

```
Source Code
    ↓
[1] Lexical Analysis (Lexer)
    ↓
Tokens
    ↓
[2] Syntax Analysis (Parser)
    ↓
Abstract Syntax Tree (AST)
    ↓
[3] Semantic Analysis
    ↓
Validated AST
    ↓
[4] Code Generation
    ↓
Output (bytecode, machine code, or LLVM IR)
```

Let's explore each phase in detail.

---

## Phase 1: Lexical Analysis (Lexer) {#lexer}

The lexer (also called scanner or tokenizer) is the first phase of compilation. It reads source code as a string and breaks it into tokens.

### What is a Token?

A token is the smallest meaningful unit in your language. Think of it like breaking a sentence into words.

**Example:**
```
Source code: x = 5 + 3

Tokens:
  IDENTIFIER("x")
  EQUAL
  NUMBER(5)
  PLUS
  NUMBER(3)
```

### Token Types

Common token types include:
- **Keywords**: `if`, `while`, `function`, `return`
- **Identifiers**: variable and function names
- **Literals**: numbers, strings, booleans
- **Operators**: `+`, `-`, `*`, `/`, `==`, `!=`
- **Delimiters**: `(`, `)`, `{`, `}`, `,`, `;`
- **Whitespace/Comments**: usually ignored

### Implementing a Lexer

```go
package main

import (
    "fmt"
    "unicode"
)

type TokenType int

const (
    TOKEN_NUMBER TokenType = iota
    TOKEN_PLUS
    TOKEN_MINUS
    TOKEN_MULTIPLY
    TOKEN_DIVIDE
    TOKEN_LPAREN
    TOKEN_RPAREN
    TOKEN_EOF
)

type Token struct {
    Type  TokenType
    Value string
}

type Lexer struct {
    input string
    pos   int
    ch    byte
}

func NewLexer(input string) *Lexer {
    l := &Lexer{input: input}
    l.readChar()
    return l
}

func (l *Lexer) readChar() {
    if l.pos >= len(l.input) {
        l.ch = 0 // EOF
    } else {
        l.ch = l.input[l.pos]
    }
    l.pos++
}

func (l *Lexer) skipWhitespace() {
    for l.ch == ' ' || l.ch == '\t' || l.ch == '\n' || l.ch == '\r' {
        l.readChar()
    }
}

func (l *Lexer) readNumber() string {
    start := l.pos - 1
    for unicode.IsDigit(rune(l.ch)) {
        l.readChar()
    }
    return l.input[start : l.pos-1]
}

func (l *Lexer) NextToken() Token {
    l.skipWhitespace()

    var tok Token

    switch l.ch {
    case '+':
        tok = Token{Type: TOKEN_PLUS, Value: "+"}
        l.readChar()
    case '-':
        tok = Token{Type: TOKEN_MINUS, Value: "-"}
        l.readChar()
    case '*':
        tok = Token{Type: TOKEN_MULTIPLY, Value: "*"}
        l.readChar()
    case '/':
        tok = Token{Type: TOKEN_DIVIDE, Value: "/"}
        l.readChar()
    case '(':
        tok = Token{Type: TOKEN_LPAREN, Value: "("}
        l.readChar()
    case ')':
        tok = Token{Type: TOKEN_RPAREN, Value: ")"}
        l.readChar()
    case 0:
        tok = Token{Type: TOKEN_EOF, Value: ""}
    default:
        if unicode.IsDigit(rune(l.ch)) {
            tok.Type = TOKEN_NUMBER
            tok.Value = l.readNumber()
            return tok
        }
    }

    return tok
}

// Usage
func main() {
    lexer := NewLexer("3 + 5 * (2 - 1)")
    
    for {
        token := lexer.NextToken()
        fmt.Printf("%v\n", token)
        if token.Type == TOKEN_EOF {
            break
        }
    }
}
```

### Key Concepts

**Position Tracking**: The lexer maintains a position in the input string and advances through it character by character.

**Lookahead**: Sometimes you need to peek at the next character to decide what token you're reading. For example, `=` vs `==`.

**Error Handling**: When you encounter an unexpected character, report a lexical error with the line and column number.

---

## Phase 2: Parsing {#parser}

The parser takes tokens from the lexer and builds an Abstract Syntax Tree (AST). The AST represents the hierarchical structure of your program.

### What is an AST?

An AST is a tree representation of your code's structure.

**Example:**
```
Code: 3 + 5 * 2

AST:
       +
      / \
     3   *
        / \
       5   2
```

This tree correctly represents that multiplication happens before addition (operator precedence).

### Grammar

Before building a parser, you need to define your language's grammar. This specifies what constitutes valid syntax.

**Example grammar for arithmetic expressions:**
```
expression  → term ((PLUS | MINUS) term)*
term        → factor ((MULTIPLY | DIVIDE) factor)*
factor      → NUMBER | LPAREN expression RPAREN
```

### Parser Types

**1. Recursive Descent Parser** (easiest to hand-write)
- Each grammar rule becomes a function
- Functions call each other recursively
- Best for learning

**2. Pratt Parser** (great for expressions)
- Handles operator precedence elegantly
- Good for languages with many operators

**3. Parser Generators** (for complex languages)
- Tools like ANTLR, yacc, bison
- You write grammar, tool generates parser

### Implementing a Recursive Descent Parser

```go
package main

import (
    "fmt"
    "strconv"
)

// AST Node types
type Node interface {
    String() string
}

type NumberNode struct {
    Value int
}

func (n NumberNode) String() string {
    return fmt.Sprintf("%d", n.Value)
}

type BinaryOpNode struct {
    Left     Node
    Operator string
    Right    Node
}

func (n BinaryOpNode) String() string {
    return fmt.Sprintf("(%s %s %s)", n.Left, n.Operator, n.Right)
}

// Parser
type Parser struct {
    lexer   *Lexer
    current Token
}

func NewParser(lexer *Lexer) *Parser {
    p := &Parser{lexer: lexer}
    p.advance()
    return p
}

func (p *Parser) advance() {
    p.current = p.lexer.NextToken()
}

func (p *Parser) expect(tokenType TokenType) {
    if p.current.Type != tokenType {
        panic(fmt.Sprintf("Expected %v, got %v", tokenType, p.current.Type))
    }
    p.advance()
}

// expression → term ((PLUS | MINUS) term)*
func (p *Parser) parseExpression() Node {
    node := p.parseTerm()

    for p.current.Type == TOKEN_PLUS || p.current.Type == TOKEN_MINUS {
        op := p.current.Value
        p.advance()
        right := p.parseTerm()
        node = BinaryOpNode{Left: node, Operator: op, Right: right}
    }

    return node
}

// term → factor ((MULTIPLY | DIVIDE) factor)*
func (p *Parser) parseTerm() Node {
    node := p.parseFactor()

    for p.current.Type == TOKEN_MULTIPLY || p.current.Type == TOKEN_DIVIDE {
        op := p.current.Value
        p.advance()
        right := p.parseFactor()
        node = BinaryOpNode{Left: node, Operator: op, Right: right}
    }

    return node
}

// factor → NUMBER | LPAREN expression RPAREN
func (p *Parser) parseFactor() Node {
    if p.current.Type == TOKEN_NUMBER {
        value, _ := strconv.Atoi(p.current.Value)
        p.advance()
        return NumberNode{Value: value}
    }

    if p.current.Type == TOKEN_LPAREN {
        p.advance()
        node := p.parseExpression()
        p.expect(TOKEN_RPAREN)
        return node
    }

    panic("Unexpected token in factor")
}

func (p *Parser) Parse() Node {
    return p.parseExpression()
}

// Usage
func main() {
    lexer := NewLexer("3 + 5 * 2")
    parser := NewParser(lexer)
    ast := parser.Parse()
    fmt.Println(ast) // (3 + (5 * 2))
}
```

### Key Concepts

**Operator Precedence**: The parser must respect that `*` binds tighter than `+`. This is why `term` handles multiplication and `expression` handles addition.

**Left Recursion**: Grammar rules that reference themselves on the left side can cause infinite recursion. Use loops instead: `term ((PLUS | MINUS) term)*`

**Error Recovery**: When syntax errors occur, decide whether to:
- Stop parsing (panic mode)
- Skip to next statement (synchronization)
- Insert missing tokens (error correction)

---

## Phase 3: Semantic Analysis {#semantic}

After parsing, you have a syntactically correct AST. But is it semantically valid? This phase checks that the program makes sense.

### What Semantic Analysis Does

1. **Type Checking**: Ensure operations are valid for their types
2. **Symbol Resolution**: Check that variables/functions are defined before use
3. **Scope Checking**: Verify variables are used in valid scopes
4. **Flow Analysis**: Detect unreachable code, uninitialized variables

### Symbol Table

A symbol table tracks what identifiers (variables, functions) exist and their properties.

```go
type Symbol struct {
    Name  string
    Type  string
    Scope int
}

type SymbolTable struct {
    symbols map[string]Symbol
    scope   int
}

func NewSymbolTable() *SymbolTable {
    return &SymbolTable{
        symbols: make(map[string]Symbol),
        scope:   0,
    }
}

func (st *SymbolTable) Define(name, typ string) {
    st.symbols[name] = Symbol{
        Name:  name,
        Type:  typ,
        Scope: st.scope,
    }
}

func (st *SymbolTable) Lookup(name string) (Symbol, bool) {
    sym, found := st.symbols[name]
    return sym, found
}

func (st *SymbolTable) EnterScope() {
    st.scope++
}

func (st *SymbolTable) ExitScope() {
    // Remove symbols from current scope
    for name, sym := range st.symbols {
        if sym.Scope == st.scope {
            delete(st.symbols, name)
        }
    }
    st.scope--
}
```

### Type Checking Example

```go
type TypeChecker struct {
    symbolTable *SymbolTable
}

func (tc *TypeChecker) checkBinaryOp(node BinaryOpNode) string {
    leftType := tc.checkNode(node.Left)
    rightType := tc.checkNode(node.Right)

    if leftType != rightType {
        panic(fmt.Sprintf("Type mismatch: %s %s %s", 
            leftType, node.Operator, rightType))
    }

    switch node.Operator {
    case "+", "-", "*", "/":
        if leftType != "int" && leftType != "float" {
            panic("Arithmetic operators require numeric types")
        }
        return leftType
    case "==", "!=", "<", ">":
        return "bool"
    default:
        panic("Unknown operator")
    }
}

func (tc *TypeChecker) checkNode(node Node) string {
    switch n := node.(type) {
    case NumberNode:
        return "int"
    case BinaryOpNode:
        return tc.checkBinaryOp(n)
    case VariableNode:
        sym, found := tc.symbolTable.Lookup(n.Name)
        if !found {
            panic(fmt.Sprintf("Undefined variable: %s", n.Name))
        }
        return sym.Type
    default:
        panic("Unknown node type")
    }
}
```

### Semantic Errors to Catch

```
// Undefined variable
print(x)  // Error: x is not defined

// Type mismatch
x: int = 5
y: string = "hello"
z = x + y  // Error: cannot add int and string

// Wrong number of arguments
function add(a, b) { return a + b }
add(1)  // Error: expected 2 arguments, got 1

// Return outside function
return 5  // Error: return statement outside function

// Using value before assignment
print(x)
x = 5  // Error: x used before assignment
```

---

## Phase 4: Code Generation {#codegen}

After semantic analysis, you have a validated AST. Now you need to generate executable code. The approach depends on your execution model.

### For Interpreters

Generate nothing - directly execute the AST.

### For Bytecode VMs

Generate bytecode instructions.

```go
type Compiler struct {
    bytecode []byte
    constants []interface{}
}

func (c *Compiler) emit(opcode byte, operands ...byte) {
    c.bytecode = append(c.bytecode, opcode)
    c.bytecode = append(c.bytecode, operands...)
}

func (c *Compiler) addConstant(value interface{}) int {
    c.constants = append(c.constants, value)
    return len(c.constants) - 1
}

func (c *Compiler) compile(node Node) {
    switch n := node.(type) {
    case NumberNode:
        idx := c.addConstant(n.Value)
        c.emit(OP_LOAD_CONST, byte(idx))
    
    case BinaryOpNode:
        c.compile(n.Left)
        c.compile(n.Right)
        
        switch n.Operator {
        case "+":
            c.emit(OP_ADD)
        case "-":
            c.emit(OP_SUB)
        case "*":
            c.emit(OP_MUL)
        case "/":
            c.emit(OP_DIV)
        }
    }
}
```

### For AOT Compilers (LLVM)

Generate LLVM IR (covered in detail later).

### For Native Compilers

Generate assembly or machine code directly (very complex).

---

## Execution Models {#execution}

Now let's explore each execution model in depth.

---

## Interpreters {#interpreters}

An interpreter directly executes the AST without compiling to any intermediate form.

### How It Works

The interpreter walks the AST tree and performs the operation at each node.

### Implementation

```go
type Interpreter struct {
    variables map[string]interface{}
}

func NewInterpreter() *Interpreter {
    return &Interpreter{
        variables: make(map[string]interface{}),
    }
}

func (interp *Interpreter) eval(node Node) interface{} {
    switch n := node.(type) {
    case NumberNode:
        return n.Value
    
    case BinaryOpNode:
        left := interp.eval(n.Left).(int)
        right := interp.eval(n.Right).(int)
        
        switch n.Operator {
        case "+":
            return left + right
        case "-":
            return left - right
        case "*":
            return left * right
        case "/":
            return left / right
        default:
            panic("Unknown operator")
        }
    
    case AssignmentNode:
        value := interp.eval(n.Value)
        interp.variables[n.Name] = value
        return value
    
    case VariableNode:
        value, found := interp.variables[n.Name]
        if !found {
            panic(fmt.Sprintf("Undefined variable: %s", n.Name))
        }
        return value
    
    default:
        panic("Unknown node type")
    }
}

// Usage
func main() {
    // AST for: x = 5; y = x + 3; print(y)
    lexer := NewLexer("5 + 3 * 2")
    parser := NewParser(lexer)
    ast := parser.Parse()
    
    interpreter := NewInterpreter()
    result := interpreter.eval(ast)
    fmt.Println(result) // 11
}
```

### Advantages

- Simple to implement
- Easy to debug
- Can start execution immediately
- Can provide detailed runtime error messages

### Disadvantages

- Very slow (10-100x slower than native)
- Repeated AST traversal overhead
- No optimization opportunities
- High memory usage (storing AST in memory)

### When to Use

- Scripting languages
- Configuration files
- Learning/prototyping
- When development speed matters more than execution speed

---

## Virtual Machines (VM) {#vm}

A VM executes bytecode - a low-level, portable instruction format.

### What is Bytecode?

Bytecode is an intermediate representation between source code and machine code. It's a sequence of instructions for a virtual machine.

**Example:**
```
Source: x = 5 + 3

Bytecode:
LOAD_CONST 0    ; load 5
LOAD_CONST 1    ; load 3
ADD             ; add them
STORE_VAR 0     ; store in variable x
```

### Bytecode Format

Each instruction (opcode) is typically one byte, followed by operands.

```go
// Opcodes
const (
    OP_LOAD_CONST = 0x01
    OP_LOAD_VAR   = 0x02
    OP_STORE_VAR  = 0x03
    OP_ADD        = 0x04
    OP_SUB        = 0x05
    OP_MUL        = 0x06
    OP_DIV        = 0x07
    OP_PRINT      = 0x08
    OP_HALT       = 0x09
)

// Example bytecode program
bytecode := []byte{
    OP_LOAD_CONST, 0,    // load constant at index 0
    OP_LOAD_CONST, 1,    // load constant at index 1
    OP_ADD,              // add
    OP_PRINT,            // print result
    OP_HALT,             // stop
}
```

### VM Architecture: Stack-Based vs Register-Based

**Stack-Based VM** (easier to implement):
- Uses a stack for all operations
- Push operands, pop results
- Examples: JVM, Python, WebAssembly

```
PUSH 5       stack: [5]
PUSH 3       stack: [5, 3]
ADD          stack: [8]
```

**Register-Based VM** (more efficient):
- Uses virtual registers
- Explicitly specify source and destination
- Examples: Lua 5.0+, Dalvik (Android)

```
LOAD R1, 5     R1 = 5
LOAD R2, 3     R2 = 3
ADD R3, R1, R2 R3 = R1 + R2
```

### Implementing a Stack-Based VM

```go
type VM struct {
    bytecode  []byte
    ip        int              // instruction pointer
    stack     []interface{}
    constants []interface{}
    variables []interface{}
}

func NewVM(bytecode []byte, constants []interface{}) *VM {
    return &VM{
        bytecode:  bytecode,
        ip:        0,
        stack:     make([]interface{}, 0, 256),
        constants: constants,
        variables: make([]interface{}, 256),
    }
}

func (vm *VM) push(value interface{}) {
    vm.stack = append(vm.stack, value)
}

func (vm *VM) pop() interface{} {
    if len(vm.stack) == 0 {
        panic("Stack underflow")
    }
    value := vm.stack[len(vm.stack)-1]
    vm.stack = vm.stack[:len(vm.stack)-1]
    return value
}

func (vm *VM) run() {
    for vm.ip < len(vm.bytecode) {
        opcode := vm.bytecode[vm.ip]
        vm.ip++

        switch opcode {
        case OP_LOAD_CONST:
            idx := vm.bytecode[vm.ip]
            vm.ip++
            vm.push(vm.constants[idx])

        case OP_LOAD_VAR:
            idx := vm.bytecode[vm.ip]
            vm.ip++
            vm.push(vm.variables[idx])

        case OP_STORE_VAR:
            idx := vm.bytecode[vm.ip]
            vm.ip++
            vm.variables[idx] = vm.pop()

        case OP_ADD:
            right := vm.pop().(int)
            left := vm.pop().(int)
            vm.push(left + right)

        case OP_SUB:
            right := vm.pop().(int)
            left := vm.pop().(int)
            vm.push(left - right)

        case OP_MUL:
            right := vm.pop().(int)
            left := vm.pop().(int)
            vm.push(left * right)

        case OP_DIV:
            right := vm.pop().(int)
            left := vm.pop().(int)
            vm.push(left / right)

        case OP_PRINT:
            fmt.Println(vm.pop())

        case OP_HALT:
            return

        default:
            panic(fmt.Sprintf("Unknown opcode: 0x%02x", opcode))
        }
    }
}

// Usage
func main() {
    // Program: print(5 + 3 * 2)
    constants := []interface{}{5, 3, 2}
    
    bytecode := []byte{
        OP_LOAD_CONST, 0,  // push 5
        OP_LOAD_CONST, 1,  // push 3
        OP_LOAD_CONST, 2,  // push 2
        OP_MUL,            // 3 * 2 = 6
        OP_ADD,            // 5 + 6 = 11
        OP_PRINT,          // print 11
        OP_HALT,
    }
    
    vm := NewVM(bytecode, constants)
    vm.run()  // Output: 11
}
```

### Control Flow in VM

For conditionals and loops, you need jump instructions:

```go
const (
    OP_JUMP         = 0x10
    OP_JUMP_IF_FALSE = 0x11
)

case OP_JUMP:
    // Read 2-byte offset
    offset := int(vm.bytecode[vm.ip])<<8 | int(vm.bytecode[vm.ip+1])
    vm.ip = offset

case OP_JUMP_IF_FALSE:
    offset := int(vm.bytecode[vm.ip])<<8 | int(vm.bytecode[vm.ip+1])
    vm.ip += 2
    condition := vm.pop().(bool)
    if !condition {
        vm.ip = offset
    }
```

Example bytecode for `if x > 5 { print(1) }`:

```
LOAD_VAR 0        ; load x
LOAD_CONST 5      ; load 5
GREATER_THAN      ; x > 5
JUMP_IF_FALSE 10  ; if false, jump to address 10
LOAD_CONST 1      ; load 1
PRINT             ; print it
; address 10:
HALT
```

### Function Calls in VM

Functions require a call stack to manage activation records (stack frames).

```go
type Frame struct {
    returnAddr int
    localVars  []interface{}
}

type VM struct {
    // ... previous fields ...
    frames []Frame
}

const (
    OP_CALL   = 0x20
    OP_RETURN = 0x21
)

case OP_CALL:
    funcAddr := int(vm.bytecode[vm.ip])<<8 | int(vm.bytecode[vm.ip+1])
    vm.ip += 2
    
    // Push new frame
    frame := Frame{
        returnAddr: vm.ip,
        localVars:  make([]interface{}, 256),
    }
    vm.frames = append(vm.frames, frame)
    vm.ip = funcAddr

case OP_RETURN:
    // Pop frame
    frame := vm.frames[len(vm.frames)-1]
    vm.frames = vm.frames[:len(vm.frames)-1]
    vm.ip = frame.returnAddr
```

### Advantages of VMs

- Portable (bytecode runs anywhere)
- Faster than interpreters (bytecode is more compact than AST)
- Can add optimization passes on bytecode
- Easier to implement than native code generation

### Disadvantages

- Still slower than native code (5-50x)
- Extra compilation step
- Runtime overhead of instruction dispatch

### When to Use

- When portability matters (Java, Python)
- When you want some speed improvement over interpreters
- As a stepping stone to JIT compilation

---

## Just-In-Time (JIT) Compilation {#jit}

JIT compilation combines the benefits of bytecode VMs with native code performance.

### How JIT Works

1. Start by interpreting bytecode (fast startup)
2. Profile code as it runs (find "hot" code paths)
3. Compile hot code to native machine code
4. Execute native code directly
5. Fall back to interpreter for cold code

### JIT Compilation Process

```
Bytecode → Interpreter → Profiler
                ↓
           (identifies hot code)
                ↓
           JIT Compiler
                ↓
           Native Code → Execute
```

### Tiered Compilation

Modern JITs use multiple tiers:

**Tier 0: Interpreter**
- No compilation
- Collect profiling data
- Very fast startup

**Tier 1: Quick JIT**
- Fast compilation
- Minimal optimization
- Better than interpreter

**Tier 2: Optimizing JIT**
- Slow compilation
- Heavy optimization
- Best performance

### Simple JIT Example Concept

```go
type JIT struct {
    vm              *VM
    hotThreshold    int
    executionCounts map[int]int  // bytecode address → count
    nativeCache     map[int]func() // bytecode address → native function
}

func (jit *JIT) run() {
    for jit.vm.ip < len(jit.vm.bytecode) {
        addr := jit.vm.ip
        
        // Check if this code is hot
        jit.executionCounts[addr]++
        if jit.executionCounts[addr] > jit.hotThreshold {
            // Compile to native if not already compiled
            if nativeFunc, exists := jit.nativeCache[addr]; !exists {
                nativeFunc = jit.compileToNative(addr)
                jit.nativeCache[addr] = nativeFunc
            }
            
            // Execute native code
            jit.nativeCache[addr]()
        } else {
            // Execute bytecode normally
            jit.vm.step()
        }
    }
}

func (jit *JIT) compileToNative(addr int) func() {
    // This is where you'd generate native machine code
    // In reality, this is very complex and platform-specific
    // You'd use a library like LLVM or write assembly directly
    
    // Pseudo-code:
    // 1. Analyze bytecode sequence starting at addr
    // 2. Generate native x86/ARM instructions
    // 3. Allocate executable memory
    // 4. Copy machine code to executable memory
    // 5. Return function pointer
    
    return func() {
        // Native code executes here
    }
}
```

### Real JIT Implementation Challenges

**1. Generating Machine Code**

You need to emit actual CPU instructions:

```
// x86-64 assembly for: add rax, rbx
bytes := []byte{0x48, 0x01, 0xD8}
```

**2. Executable Memory**

Normal memory isn't executable for security. You need to:
```go
// Allocate executable memory (platform-specific)
memory := syscall.Mmap(
    -1, 0, size,
    syscall.PROT_READ|syscall.PROT_WRITE|syscall.PROT_EXEC,
    syscall.MAP_PRIVATE|syscall.MAP_ANONYMOUS,
)

// Copy machine code
copy(memory, machineCode)

// Execute
funcPtr := (*func())(unsafe.Pointer(&memory[0]))
funcPtr()
```

**3. Deoptimization**

Sometimes optimizations make wrong assumptions. JIT needs to "bail out" back to interpreter:

```
Optimized: x is always an integer
Reality: x becomes a string
Action: Deoptimize, run in interpreter
```

### JIT Optimization Techniques

**1. Inline Caching**
Cache method/property lookups:
```
First call: obj.method() → slow lookup
Subsequent calls: use cached address → fast
```

**2. Function Inlining**
Replace function calls with function body:
```
Before: result = add(3, 5)
After:  result = 3 + 5
```

**3. Type Specialization**
Generate code for specific types:
```
Generic: function add(a, b) { return a + b }
Specialized for ints: return (int)a + (int)b  // no type checks
```

**4. Dead Code Elimination**
Remove code that never executes:
```
if (true) { x = 1 } else { x = 2 }
Optimized: x = 1
```

**5. Loop Unrolling**
Reduce loop overhead:
```
for i in 0..4: sum += arr[i]
Unrolled: sum += arr[0] + arr[1] + arr[2] + arr[3]
```

### JIT Profiling

JITs collect runtime information:

```go
type Profile struct {
    typeFrequency   map[string]int  // what types are used
    branchTaken     map[int]int     // which branches execute
    loopIterations  map[int]int     // how many loop iterations
    callSites       map[int]string  // what functions are called
}

func (jit *JIT) profile(addr int, value interface{}) {
    // Record type
    typ := reflect.TypeOf(value).String()
    jit.profile.typeFrequency[typ]++
    
    // Use this data for optimization decisions
    if jit.profile.typeFrequency["int"] > 1000 {
        // Generate int-specialized code
    }
}
```

### Advantages of JIT

- Near-native performance after warmup
- Can optimize based on actual runtime behavior
- Can specialize code for specific inputs
- Still portable (bytecode is portable)

### Disadvantages

- Complex to implement
- Slow startup (warmup time)
- High memory usage (stores multiple code versions)
- Unpredictable performance (depends on profiling)

### When to Use

- Long-running applications (servers, browsers)
- When both startup time and peak performance matter
- When you have resources for complex implementation
- Examples: JavaScript engines, modern JVM

---

## Ahead-of-Time (AOT) Compilation {#aot}

AOT compilers translate source code directly to native machine code before execution.

### How AOT Works

```
Source Code
    ↓
Lexer → Parser → Semantic Analysis
    ↓
Code Generator
    ↓
Native Machine Code (x86, ARM, etc.)
    ↓
Linker
    ↓
Executable Binary
```

### Code Generation Approaches

**1. Direct Assembly Generation**
- Write assembly directly
- Very difficult
- Full control

**2. Use LLVM**
- Generate LLVM IR (text format)
- LLVM handles optimization and code generation
- Much easier (recommended approach)

**3. Transpile to C**
- Generate C code
- Use existing C compiler (gcc, clang)
- Simple but less control

### Target Architectures

Different CPUs have different instruction sets:

**x86-64 (Intel/AMD):**
```asm
mov rax, 5      ; load 5 into register rax
add rax, 3      ; add 3 to rax
```

**ARM64 (Apple M1/M2, mobile):**
```asm
mov x0, #5      ; load 5 into register x0
add x0, x0, #3  ; add 3 to x0
```

**RISC-V:**
```asm
li t0, 5        ; load immediate 5
addi t0, t0, 3  ; add immediate 3
```

AOT compilers must support all target architectures. This is why LLVM is popular - it handles this for you.

### Calling Conventions

When calling functions, you must follow platform-specific rules:

**x86-64 System V (Linux/macOS):**
- First 6 integer args in: RDI, RSI, RDX, RCX, R8, R9
- Return value in RAX
- Caller saves some registers, callee saves others

**Windows x64:**
- First 4 args in: RCX, RDX, R8, R9
- Different calling convention

**ARM64:**
- First 8 args in: X0-X7
- Return in X0

This complexity is another reason to use LLVM.

### Linking

After compilation, the linker combines:
- Your compiled code
- Standard library
- System libraries
- Startup code

```
main.o + libc.a + crt0.o → executable
```

### Advantages of AOT

- Fastest execution (no runtime overhead)
- Predictable performance
- Smaller runtime (no JIT compiler needed)
- Can optimize with full program knowledge

### Disadvantages

- Slow compilation
- Not portable (must compile for each platform)
- Cannot optimize based on runtime behavior
- Large executable size (includes everything)

### When to Use

- Performance-critical applications
- Systems programming
- Embedded systems
- Command-line tools
- Examples: C, C++, Rust, Go

---

## Using LLVM {#llvm}

LLVM is a compiler infrastructure that handles the hard parts of code generation.

### What LLVM Provides

1. Intermediate Representation (IR)
2. Optimization passes
3. Code generation for many architectures
4. Tools for building compilers

### LLVM IR

LLVM IR is a low-level, typed, assembly-like language.

**Example LLVM IR:**
```llvm
; Function: int add(int a, int b) { return a + b; }

define i32 @add(i32 %a, i32 %b) {
entry:
  %result = add i32 %a, %b
  ret i32 %result
}

; Main function
define i32 @main() {
entry:
  %1 = call i32 @add(i32 5, i32 3)
  ret i32 %1
}
```

### LLVM IR Syntax

**Types:**
```llvm
i32         ; 32-bit integer
i64         ; 64-bit integer
float       ; 32-bit float
double      ; 64-bit float
i8*         ; pointer to 8-bit integer (char*)
[10 x i32]  ; array of 10 integers
{i32, i8*}  ; struct with int and pointer
```

**Instructions:**
```llvm
; Arithmetic
%result = add i32 %a, %b
%result = sub i32 %a, %b
%result = mul i32 %a, %b
%result = sdiv i32 %a, %b  ; signed division

; Comparisons
%result = icmp eq i32 %a, %b   ; equal
%result = icmp slt i32 %a, %b  ; signed less than
%result = icmp sgt i32 %a, %b  ; signed greater than

; Memory
%ptr = alloca i32              ; allocate stack space
store i32 5, i32* %ptr         ; store 5 at pointer
%value = load i32, i32* %ptr   ; load from pointer

; Control flow
br label %next                 ; unconditional branch
br i1 %cond, label %then, label %else  ; conditional branch

; Function calls
%result = call i32 @func(i32 %arg)
ret i32 %result
```

### Generating LLVM IR from AST

```go
import (
    "fmt"
    "strings"
)

type LLVMGenerator struct {
    output      strings.Builder
    labelCount  int
    tmpCount    int
}

func (g *LLVMGenerator) newLabel() string {
    g.labelCount++
    return fmt.Sprintf("label%d", g.labelCount)
}

func (g *LLVMGenerator) newTemp() string {
    g.tmpCount++
    return fmt.Sprintf("%%t%d", g.tmpCount)
}

func (g *LLVMGenerator) generate(node Node) string {
    switch n := node.(type) {
    case NumberNode:
        // Literals are used directly
        return fmt.Sprintf("%d", n.Value)
    
    case BinaryOpNode:
        left := g.generate(n.Left)
        right := g.generate(n.Right)
        result := g.newTemp()
        
        var op string
        switch n.Operator {
        case "+":
            op = "add"
        case "-":
            op = "sub"
        case "*":
            op = "mul"
        case "/":
            op = "sdiv"
        }
        
        g.output.WriteString(fmt.Sprintf("  %s = %s i32 %s, %s\n",
            result, op, left, right))
        return result
    
    case VariableNode:
        // Load variable
        result := g.newTemp()
        g.output.WriteString(fmt.Sprintf("  %s = load i32, i32* %%%s\n",
            result, n.Name))
        return result
    
    case AssignmentNode:
        value := g.generate(n.Value)
        g.output.WriteString(fmt.Sprintf("  store i32 %s, i32* %%%s\n",
            value, n.Name))
        return value
    }
    
    return ""
}

func (g *LLVMGenerator) generateFunction(name string, body Node) string {
    g.output.WriteString(fmt.Sprintf("define i32 @%s() {\n", name))
    g.output.WriteString("entry:\n")
    
    result := g.generate(body)
    
    g.output.WriteString(fmt.Sprintf("  ret i32 %s\n", result))
    g.output.WriteString("}\n")
    
    return g.output.String()
}

// Usage
func main() {
    // AST for: 5 + 3 * 2
    ast := BinaryOpNode{
        Left: NumberNode{Value: 5},
        Operator: "+",
        Right: BinaryOpNode{
            Left: NumberNode{Value: 3},
            Operator: "*",
            Right: NumberNode{Value: 2},
        },
    }
    
    gen := &LLVMGenerator{}
    llvmIR := gen.generateFunction("main", ast)
    fmt.Println(llvmIR)
}
```

Output:
```llvm
define i32 @main() {
entry:
  %t1 = mul i32 3, 2
  %t2 = add i32 5, %t1
  ret i32 %t2
}
```

### Variables in LLVM

Variables must be allocated on the stack:

```go
func (g *LLVMGenerator) generateVariableDeclaration(name string) {
    g.output.WriteString(fmt.Sprintf("  %%%s = alloca i32\n", name))
}

// AST for: int x = 5
func (g *LLVMGenerator) generateAssignment(name string, value Node) {
    // Allocate variable if not exists
    g.generateVariableDeclaration(name)
    
    // Generate value
    val := g.generate(value)
    
    // Store
    g.output.WriteString(fmt.Sprintf("  store i32 %s, i32* %%%s\n", val, name))
}
```

### Control Flow in LLVM

**If statement:**
```llvm
; if (x > 5) { y = 1 } else { y = 2 }

  %cond = icmp sgt i32 %x, 5
  br i1 %cond, label %then, label %else

then:
  store i32 1, i32* %y
  br label %end

else:
  store i32 2, i32* %y
  br label %end

end:
  ; continue here
```

**While loop:**
```llvm
; while (x < 10) { x = x + 1 }

  br label %loop

loop:
  %x_val = load i32, i32* %x
  %cond = icmp slt i32 %x_val, 10
  br i1 %cond, label %body, label %end

body:
  %x_val2 = load i32, i32* %x
  %inc = add i32 %x_val2, 1
  store i32 %inc, i32* %x
  br label %loop

end:
  ; continue here
```

### Functions in LLVM

```llvm
; Function declaration
define i32 @add(i32 %a, i32 %b) {
entry:
  %result = add i32 %a, %b
  ret i32 %result
}

; Calling the function
define i32 @main() {
entry:
  %result = call i32 @add(i32 5, i32 3)
  ret i32 %result
}
```

### Using LLVM Tools

After generating LLVM IR, use LLVM tools to compile:

```bash
# Optimize LLVM IR
opt -O3 input.ll -o optimized.bc

# Generate assembly
llc optimized.bc -o output.s

# Generate object file
llc optimized.bc -filetype=obj -o output.o

# Link to executable
clang output.o -o program

# Or do it all at once
clang input.ll -o program
```

### Go Bindings for LLVM

**Option 1: llir/llvm (Pure Go, generates text)**
```go
import (
    "github.com/llir/llvm/ir"
    "github.com/llir/llvm/ir/types"
    "github.com/llir/llvm/ir/constant"
)

func main() {
    // Create module
    m := ir.NewModule()
    
    // Create main function
    mainFunc := m.NewFunc("main", types.I32)
    block := mainFunc.NewBlock("")
    
    // Generate: return 5 + 3
    five := constant.NewInt(types.I32, 5)
    three := constant.NewInt(types.I32, 3)
    result := block.NewAdd(five, three)
    block.NewRet(result)
    
    // Print LLVM IR
    fmt.Println(m)
}
```

**Option 2: tinygo-org/go-llvm (CGo bindings to LLVM C API)**
```go
import "github.com/tinygo-org/go-llvm"

func main() {
    context := llvm.NewContext()
    module := context.NewModule("my_module")
    builder := context.NewBuilder()
    
    // Create function
    funcType := llvm.FunctionType(llvm.Int32Type(), nil, false)
    mainFunc := llvm.AddFunction(module, "main", funcType)
    
    // Create basic block
    block := context.AddBasicBlock(mainFunc, "entry")
    builder.SetInsertPointAtEnd(block)
    
    // Generate code
    five := llvm.ConstInt(llvm.Int32Type(), 5, false)
    three := llvm.ConstInt(llvm.Int32Type(), 3, false)
    result := builder.CreateAdd(five, three, "result")
    builder.CreateRet(result)
    
    // Output
    module.Dump()
}
```

### LLVM Optimization Levels

```bash
# No optimization
clang -O0 input.ll -o program

# Basic optimization
clang -O1 input.ll -o program

# Moderate optimization
clang -O2 input.ll -o program

# Aggressive optimization
clang -O3 input.ll -o program

# Size optimization
clang -Os input.ll -o program
```

### Advantages of Using LLVM

- Don't need to learn assembly
- Automatic optimization
- Cross-platform code generation
- Battle-tested infrastructure
- Used by Rust, Swift, Clang, Julia

### Disadvantages of Using LLVM

- Large dependency
- Slower compilation than simpler approaches
- Learning curve for LLVM IR
- Less control than direct assembly

---

## Building Your First Language {#first-lang}

Let's put it all together and build a simple language.

### Language Specification

**Syntax:**
```
program    → statement*
statement  → assignment | expression
assignment → IDENT "=" expression
expression → term (('+' | '-') term)*
term       → factor (('*' | '/') factor)*
factor     → NUMBER | IDENT | '(' expression ')'
```

**Example program:**
```
x = 5
y = 3
result = x + y * 2
```

### Step 1: Lexer

```go
type TokenType int

const (
    TOKEN_NUMBER TokenType = iota
    TOKEN_IDENT
    TOKEN_EQUAL
    TOKEN_PLUS
    TOKEN_MINUS
    TOKEN_MULTIPLY
    TOKEN_DIVIDE
    TOKEN_LPAREN
    TOKEN_RPAREN
    TOKEN_NEWLINE
    TOKEN_EOF
)

type Token struct {
    Type  TokenType
    Value string
}

type Lexer struct {
    input string
    pos   int
    ch    byte
}

func NewLexer(input string) *Lexer {
    l := &Lexer{input: input}
    l.readChar()
    return l
}

func (l *Lexer) readChar() {
    if l.pos >= len(l.input) {
        l.ch = 0
    } else {
        l.ch = l.input[l.pos]
    }
    l.pos++
}

func (l *Lexer) skipWhitespace() {
    for l.ch == ' ' || l.ch == '\t' || l.ch == '\r' {
        l.readChar()
    }
}

func (l *Lexer) readNumber() string {
    start := l.pos - 1
    for isDigit(l.ch) {
        l.readChar()
    }
    return l.input[start : l.pos-1]
}

func (l *Lexer) readIdentifier() string {
    start := l.pos - 1
    for isLetter(l.ch) || isDigit(l.ch) {
        l.readChar()
    }
    return l.input[start : l.pos-1]
}

func (l *Lexer) NextToken() Token {
    l.skipWhitespace()

    var tok Token

    switch l.ch {
    case '=':
        tok = Token{Type: TOKEN_EQUAL, Value: "="}
        l.readChar()
    case '+':
        tok = Token{Type: TOKEN_PLUS, Value: "+"}
        l.readChar()
    case '-':
        tok = Token{Type: TOKEN_MINUS, Value: "-"}
        l.readChar()
    case '*':
        tok = Token{Type: TOKEN_MULTIPLY, Value: "*"}
        l.readChar()
    case '/':
        tok = Token{Type: TOKEN_DIVIDE, Value: "/"}
        l.readChar()
    case '(':
        tok = Token{Type: TOKEN_LPAREN, Value: "("}
        l.readChar()
    case ')':
        tok = Token{Type: TOKEN_RPAREN, Value: ")"}
        l.readChar()
    case '\n':
        tok = Token{Type: TOKEN_NEWLINE, Value: "\n"}
        l.readChar()
    case 0:
        tok = Token{Type: TOKEN_EOF, Value: ""}
    default:
        if isDigit(l.ch) {
            tok.Type = TOKEN_NUMBER
            tok.Value = l.readNumber()
            return tok
        } else if isLetter(l.ch) {
            tok.Type = TOKEN_IDENT
            tok.Value = l.readIdentifier()
            return tok
        }
    }

    return tok
}

func isDigit(ch byte) bool {
    return ch >= '0' && ch <= '9'
}

func isLetter(ch byte) bool {
    return (ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z') || ch == '_'
}
```

### Step 2: AST Nodes

```go
type Node interface {
    node()
}

type NumberNode struct {
    Value int
}

func (n NumberNode) node() {}

type IdentNode struct {
    Name string
}

func (n IdentNode) node() {}

type BinaryOpNode struct {
    Left     Node
    Operator string
    Right    Node
}

func (n BinaryOpNode) node() {}

type AssignmentNode struct {
    Name  string
    Value Node
}

func (n AssignmentNode) node() {}

type ProgramNode struct {
    Statements []Node
}

func (n ProgramNode) node() {}
```

### Step 3: Parser

```go
type Parser struct {
    lexer   *Lexer
    current Token
}

func NewParser(lexer *Lexer) *Parser {
    p := &Parser{lexer: lexer}
    p.advance()
    return p
}

func (p *Parser) advance() {
    p.current = p.lexer.NextToken()
}

func (p *Parser) expect(tokenType TokenType) {
    if p.current.Type != tokenType {
        panic(fmt.Sprintf("Expected %v, got %v", tokenType, p.current.Type))
    }
    p.advance()
}

func (p *Parser) parseProgram() ProgramNode {
    statements := []Node{}
    
    for p.current.Type != TOKEN_EOF {
        if p.current.Type == TOKEN_NEWLINE {
            p.advance()
            continue
        }
        
        stmt := p.parseStatement()
        statements = append(statements, stmt)
        
        if p.current.Type == TOKEN_NEWLINE {
            p.advance()
        }
    }
    
    return ProgramNode{Statements: statements}
}

func (p *Parser) parseStatement() Node {
    // Check for assignment
    if p.current.Type == TOKEN_IDENT {
        name := p.current.Value
        p.advance()
        
        if p.current.Type == TOKEN_EQUAL {
            p.advance()
            value := p.parseExpression()
            return AssignmentNode{Name: name, Value: value}
        } else {
            // Put identifier back into expression
            return IdentNode{Name: name}
        }
    }
    
    return p.parseExpression()
}

func (p *Parser) parseExpression() Node {
    node := p.parseTerm()
    
    for p.current.Type == TOKEN_PLUS || p.current.Type == TOKEN_MINUS {
        op := p.current.Value
        p.advance()
        right := p.parseTerm()
        node = BinaryOpNode{Left: node, Operator: op, Right: right}
    }
    
    return node
}

func (p *Parser) parseTerm() Node {
    node := p.parseFactor()
    
    for p.current.Type == TOKEN_MULTIPLY || p.current.Type == TOKEN_DIVIDE {
        op := p.current.Value
        p.advance()
        right := p.parseFactor()
        node = BinaryOpNode{Left: node, Operator: op, Right: right}
    }
    
    return node
}

func (p *Parser) parseFactor() Node {
    if p.current.Type == TOKEN_NUMBER {
        value, _ := strconv.Atoi(p.current.Value)
        p.advance()
        return NumberNode{Value: value}
    }
    
    if p.current.Type == TOKEN_IDENT {
        name := p.current.Value
        p.advance()
        return IdentNode{Name: name}
    }
    
    if p.current.Type == TOKEN_LPAREN {
        p.advance()
        node := p.parseExpression()
        p.expect(TOKEN_RPAREN)
        return node
    }
    
    panic("Unexpected token in factor")
}
```

### Step 4: Interpreter (Simplest Execution)

```go
type Interpreter struct {
    variables map[string]int
}

func NewInterpreter() *Interpreter {
    return &Interpreter{
        variables: make(map[string]int),
    }
}

func (interp *Interpreter) eval(node Node) int {
    switch n := node.(type) {
    case NumberNode:
        return n.Value
    
    case IdentNode:
        value, found := interp.variables[n.Name]
        if !found {
            panic(fmt.Sprintf("Undefined variable: %s", n.Name))
        }
        return value
    
    case BinaryOpNode:
        left := interp.eval(n.Left)
        right := interp.eval(n.Right)
        
        switch n.Operator {
        case "+":
            return left + right
        case "-":
            return left - right
        case "*":
            return left * right
        case "/":
            return left / right
        default:
            panic("Unknown operator")
        }
    
    case AssignmentNode:
        value := interp.eval(n.Value)
        interp.variables[n.Name] = value
        return value
    
    case ProgramNode:
        var result int
        for _, stmt := range n.Statements {
            result = interp.eval(stmt)
        }
        return result
    
    default:
        panic("Unknown node type")
    }
}
```

### Step 5: Putting It Together

```go
func main() {
    source := `
x = 5
y = 3
result = x + y * 2
`
    
    // Lex
    lexer := NewLexer(source)
    
    // Parse
    parser := NewParser(lexer)
    ast := parser.parseProgram()
    
    // Interpret
    interpreter := NewInterpreter()
    interpreter.eval(ast)
    
    // Print result
    fmt.Println("x =", interpreter.variables["x"])
    fmt.Println("y =", interpreter.variables["y"])
    fmt.Println("result =", interpreter.variables["result"])
}
```

Output:
```
x = 5
y = 3
result = 11
```

### Step 6: Compiling with LLVM (Alternative to Interpreter)

```go
type LLVMCompiler struct {
    module  *ir.Module
    builder *ir.Block
    vars    map[string]*ir.InstAlloca
}

func NewLLVMCompiler() *LLVMCompiler {
    m := ir.NewModule()
    return &LLVMCompiler{
        module: m,
        vars:   make(map[string]*ir.InstAlloca),
    }
}

func (c *LLVMCompiler) compile(node Node) value.Value {
    switch n := node.(type) {
    case NumberNode:
        return constant.NewInt(types.I32, int64(n.Value))
    
    case IdentNode:
        ptr := c.vars[n.Name]
        return c.builder.NewLoad(types.I32, ptr)
    
    case BinaryOpNode:
        left := c.compile(n.Left)
        right := c.compile(n.Right)
        
        switch n.Operator {
        case "+":
            return c.builder.NewAdd(left, right)
        case "-":
            return c.builder.NewSub(left, right)
        case "*":
            return c.builder.NewMul(left, right)
        case "/":
            return c.builder.NewSDiv(left, right)
        }
    
    case AssignmentNode:
        value := c.compile(n.Value)
        
        // Allocate if doesn't exist
        if _, exists := c.vars[n.Name]; !exists {
            c.vars[n.Name] = c.builder.NewAlloca(types.I32)
        }
        
        c.builder.NewStore(value, c.vars[n.Name])
        return value
    
    case ProgramNode:
        // Create main function
        mainFunc := c.module.NewFunc("main", types.I32)
        block := mainFunc.NewBlock("")
        c.builder = block
        
        var lastValue value.Value
        for _, stmt := range n.Statements {
            lastValue = c.compile(stmt)
        }
        
        if lastValue != nil {
            block.NewRet(lastValue)
        } else {
            block.NewRet(constant.NewInt(types.I32, 0))
        }
        
        return nil
    }
    
    return nil
}

func (c *LLVMCompiler) GetIR() string {
    return c.module.String()
}
```

---

## Performance Comparison {#performance}

### Execution Speed

Based on typical implementations:

```
Approach                    Relative Speed    Absolute Speed (example)
--------------------------------------------------------------------------------
Tree-Walking Interpreter    0.01x - 0.1x     10-100x slower than native
Bytecode VM                 0.02x - 0.2x     5-50x slower than native
JIT Compiler (warmed up)    0.2x - 1.0x      1-5x slower (can match native)
AOT Compiler                1.0x             Baseline (native speed)
AOT + Optimizations         1.0x - 1.5x      Can be faster than baseline
```

### Real-World Benchmarks

**Fibonacci (recursive, n=40):**
```
C (gcc -O3):           0.5 seconds   (baseline)
Go:                    0.6 seconds   (1.2x slower)
Rust (--release):      0.5 seconds   (same as C)
Java (HotSpot JIT):    0.7 seconds   (1.4x slower after warmup)
Node.js (V8):          1.2 seconds   (2.4x slower)
Python (CPython):      45 seconds    (90x slower)
Python (PyPy JIT):     2.5 seconds   (5x slower)
Ruby (MRI):            65 seconds    (130x slower)
```

### Compilation Time

```
Approach                    Compilation Time
--------------------------------------------------------------------------------
Tree-Walking Interpreter    Instant (just parse)
Bytecode VM                 Fast (parse + emit bytecode)
JIT Compiler                Slow initial, then compiles hot code
AOT Compiler (no opt)       Moderate
AOT Compiler (with opt)     Slow (LLVM -O3 can take seconds)
```

### Memory Usage

```
Approach                    Memory Overhead
--------------------------------------------------------------------------------
Tree-Walking Interpreter    High (stores full AST in memory)
Bytecode VM                 Moderate (compact bytecode)
JIT Compiler                High (bytecode + profiling + native code)
AOT Compiler                Low (just the program)
```

### Startup Time

```
Approach                    Startup Time
--------------------------------------------------------------------------------
Tree-Walking Interpreter    Instant
Bytecode VM                 Very fast
JIT Compiler                Slow (warmup period)
AOT Compiler                Instant (already compiled)
```

### Development Complexity

```
Approach                    Implementation Difficulty
--------------------------------------------------------------------------------
Tree-Walking Interpreter    Easy (weekend project)
Bytecode VM                 Moderate (week or two)
JIT Compiler                Hard (months, complex)
AOT with LLVM               Moderate (LLVM does hard parts)
AOT without LLVM            Very hard (architecture-specific)
```

---

## Complete Example: Calculator Language

Here's a complete, working language implementation you can build on:

```go
package main

import (
    "fmt"
    "strconv"
    "strings"
)

// ============================================
// LEXER
// ============================================

type TokenType int

const (
    TOKEN_NUMBER TokenType = iota
    TOKEN_IDENT
    TOKEN_PLUS
    TOKEN_MINUS
    TOKEN_MULTIPLY
    TOKEN_DIVIDE
    TOKEN_LPAREN
    TOKEN_RPAREN
    TOKEN_EQUAL
    TOKEN_NEWLINE
    TOKEN_EOF
)

type Token struct {
    Type  TokenType
    Value string
}

type Lexer struct {
    input string
    pos   int
    ch    byte
}

func NewLexer(input string) *Lexer {
    l := &Lexer{input: input}
    l.readChar()
    return l
}

func (l *Lexer) readChar() {
    if l.pos >= len(l.input) {
        l.ch = 0
    } else {
        l.ch = l.input[l.pos]
    }
    l.pos++
}

func (l *Lexer) skipWhitespace() {
    for l.ch == ' ' || l.ch == '\t' || l.ch == '\r' {
        l.readChar()
    }
}

func (l *Lexer) readNumber() string {
    start := l.pos - 1
    for l.ch >= '0' && l.ch <= '9' {
        l.readChar()
    }
    return l.input[start : l.pos-1]
}

func (l *Lexer) readIdent() string {
    start := l.pos - 1
    for (l.ch >= 'a' && l.ch <= 'z') || (l.ch >= 'A' && l.ch <= 'Z') || l.ch == '_' {
        l.readChar()
    }
    return l.input[start : l.pos-1]
}

func (l *Lexer) NextToken() Token {
    l.skipWhitespace()

    var tok Token
    switch l.ch {
    case '+':
        tok = Token{Type: TOKEN_PLUS, Value: "+"}
        l.readChar()
    case '-':
        tok = Token{Type: TOKEN_MINUS, Value: "-"}
        l.readChar()
    case '*':
        tok = Token{Type: TOKEN_MULTIPLY, Value: "*"}
        l.readChar()
    case '/':
        tok = Token{Type: TOKEN_DIVIDE, Value: "/"}
        l.readChar()
    case '(':
        tok = Token{Type: TOKEN_LPAREN, Value: "("}
        l.readChar()
    case ')':
        tok = Token{Type: TOKEN_RPAREN, Value: ")"}
        l.readChar()
    case '=':
        tok = Token{Type: TOKEN_EQUAL, Value: "="}
        l.readChar()
    case '\n':
        tok = Token{Type: TOKEN_NEWLINE, Value: "\n"}
        l.readChar()
    case 0:
        tok = Token{Type: TOKEN_EOF}
    default:
        if l.ch >= '0' && l.ch <= '9' {
            tok.Type = TOKEN_NUMBER
            tok.Value = l.readNumber()
        } else if (l.ch >= 'a' && l.ch <= 'z') || (l.ch >= 'A' && l.ch <= 'Z') {
            tok.Type = TOKEN_IDENT
            tok.Value = l.readIdent()
        }
    }
    return tok
}

// ============================================
// AST NODES
// ============================================

type Node interface {
    String() string
}

type NumberNode struct {
    Value int
}

func (n NumberNode) String() string {
    return fmt.Sprintf("%d", n.Value)
}

type IdentNode struct {
    Name string
}

func (n IdentNode) String() string {
    return n.Name
}

type BinaryOpNode struct {
    Left     Node
    Operator string
    Right    Node
}

func (n BinaryOpNode) String() string {
    return fmt.Sprintf("(%s %s %s)", n.Left, n.Operator, n.Right)
}

type AssignNode struct {
    Name  string
    Value Node
}

func (n AssignNode) String() string {
    return fmt.Sprintf("%s = %s", n.Name, n.Value)
}

type ProgramNode struct {
    Statements []Node
}

func (n ProgramNode) String() string {
    var sb strings.Builder
    for _, stmt := range n.Statements {
        sb.WriteString(stmt.String())
        sb.WriteString("\n")
    }
    return sb.String()
}

// ============================================
// PARSER
// ============================================

type Parser struct {
    lexer   *Lexer
    current Token
}

func NewParser(lexer *Lexer) *Parser {
    p := &Parser{lexer: lexer}
    p.advance()
    return p
}

func (p *Parser) advance() {
    p.current = p.lexer.NextToken()
}

func (p *Parser) expect(t TokenType) {
    if p.current.Type != t {
        panic(fmt.Sprintf("Expected %v, got %v", t, p.current.Type))
    }
    p.advance()
}

func (p *Parser) Parse() ProgramNode {
    statements := []Node{}
    for p.current.Type != TOKEN_EOF {
        if p.current.Type == TOKEN_NEWLINE {
            p.advance()
            continue
        }
        statements = append(statements, p.parseStatement())
        if p.current.Type == TOKEN_NEWLINE {
            p.advance()
        }
    }
    return ProgramNode{Statements: statements}
}

func (p *Parser) parseStatement() Node {
    if p.current.Type == TOKEN_IDENT {
        name := p.current.Value
        p.advance()
        if p.current.Type == TOKEN_EQUAL {
            p.advance()
            value := p.parseExpression()
            return AssignNode{Name: name, Value: value}
        }
        return IdentNode{Name: name}
    }
    return p.parseExpression()
}

func (p *Parser) parseExpression() Node {
    node := p.parseTerm()
    for p.current.Type == TOKEN_PLUS || p.current.Type == TOKEN_MINUS {
        op := p.current.Value
        p.advance()
        right := p.parseTerm()
        node = BinaryOpNode{Left: node, Operator: op, Right: right}
    }
    return node
}

func (p *Parser) parseTerm() Node {
    node := p.parseFactor()
    for p.current.Type == TOKEN_MULTIPLY || p.current.Type == TOKEN_DIVIDE {
        op := p.current.Value
        p.advance()
        right := p.parseFactor()
        node = BinaryOpNode{Left: node, Operator: op, Right: right}
    }
    return node
}

func (p *Parser) parseFactor() Node {
    if p.current.Type == TOKEN_NUMBER {
        val, _ := strconv.Atoi(p.current.Value)
        p.advance()
        return NumberNode{Value: val}
    }
    if p.current.Type == TOKEN_IDENT {
        name := p.current.Value
        p.advance()
        return IdentNode{Name: name}
    }
    if p.current.Type == TOKEN_LPAREN {
        p.advance()
        node := p.parseExpression()
        p.expect(TOKEN_RPAREN)
        return node
    }
    panic("Unexpected token")
}

// ============================================
// INTERPRETER
// ============================================

type Interpreter struct {
    vars map[string]int
}

func NewInterpreter() *Interpreter {
    return &Interpreter{vars: make(map[string]int)}
}

func (i *Interpreter) Eval(node Node) int {
    switch n := node.(type) {
    case NumberNode:
        return n.Value
    case IdentNode:
        if val, ok := i.vars[n.Name]; ok {
            return val
        }
        panic("Undefined variable: " + n.Name)
    case BinaryOpNode:
        left := i.Eval(n.Left)
        right := i.Eval(n.Right)
        switch n.Operator {
        case "+":
            return left + right
        case "-":
            return left - right
        case "*":
            return left * right
        case "/":
            return left / right
        }
    case AssignNode:
        val := i.Eval(n.Value)
        i.vars[n.Name] = val
        return val
    case ProgramNode:
        var result int
        for _, stmt := range n.Statements {
            result = i.Eval(stmt)
        }
        return result
    }
    return 0
}

// ============================================
// MAIN
// ============================================

func main() {
    source := `
x = 10
y = 20
z = x + y * 2
`

    fmt.Println("Source:")
    fmt.Println(source)

    lexer := NewLexer(source)
    parser := NewParser(lexer)
    ast := parser.Parse()

    fmt.Println("AST:")
    fmt.Println(ast.String())

    interpreter := NewInterpreter()
    interpreter.Eval(ast)

    fmt.Println("Variables:")
    fmt.Printf("x = %d\n", interpreter.vars["x"])
    fmt.Printf("y = %d\n", interpreter.vars["y"])
    fmt.Printf("z = %d\n", interpreter.vars["z"])
}
```

---

## Summary and Recommendations

### Which Approach Should You Choose?

**For Learning:**
Start with a tree-walking interpreter. It's the simplest and teaches you the fundamentals.

**For a Scripting Language:**
Build a bytecode VM. Good balance of speed and complexity. Examples: Lua, Python.

**For Performance:**
Use LLVM to generate native code. You get optimization and cross-platform support for free.

**For Maximum Control:**
JIT compilation gives you the best performance, but requires significant expertise.

### Learning Path

1. Build a tree-walking interpreter (1-2 weeks)
2. Add a bytecode compiler and VM (1-2 weeks)
3. Learn LLVM and generate native code (2-4 weeks)
4. Study JIT compilation techniques (months)

### Key Takeaways

- All language implementations follow similar initial steps: lex, parse, analyze
- The execution model determines complexity and performance
- LLVM makes AOT compilation much easier
- Start simple and iterate
- Study existing language implementations

### Resources for Further Learning

**Books:**
- "Crafting Interpreters" by Bob Nystrom (essential reading)
- "Writing An Interpreter In Go" by Thorsten Ball
- "Writing A Compiler In Go" by Thorsten Ball
- "Engineering a Compiler" by Cooper & Torczon (advanced)

**Online:**
- LLVM Tutorial: https://llvm.org/docs/tutorial/
- Compiler Explorer: https://godbolt.org/ (see how code compiles)
- Rust's compiler docs (excellent architecture examples)

**Languages to Study:**
- Lua (simple, elegant bytecode VM)
- Python (CPython source code is readable)
- Go (fast compilation, good runtime)
- Rust (modern compiler design with LLVM)

---

## Final Notes

Building a programming language is one of the most rewarding projects in computer science. You'll deeply understand:

- How computers execute code
- Why languages have certain features
- Performance implications of design choices
- The entire software stack

Start small. Build a calculator. Add variables. Add functions. Add types. Each step teaches you something new.

The language in this guide is complete and executable. Use it as a foundation. Modify it. Break it. Rebuild it. That's how you learn.

Good luck building your language.

---

## Optional: Advanced Topics

The following sections cover advanced topics that aren't essential for building a basic language but are important for production systems.

---

## Garbage Collection (Optional)

Garbage collection (GC) automatically reclaims memory that's no longer in use. While not required for all languages (C, Rust use manual/compile-time memory management), GC is essential for many high-level languages.

### Why Garbage Collection?

Manual memory management requires explicit allocation and deallocation:

```c
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);  // Must remember to free
```

Common problems:
- **Memory leaks**: Forget to free memory
- **Use-after-free**: Access memory after freeing it
- **Double-free**: Free the same memory twice
- **Dangling pointers**: Pointers to freed memory

GC eliminates these issues by automatically tracking and freeing unused memory.

### Garbage Collection Terminology

**Heap**: Dynamic memory where objects are allocated

**Roots**: Starting points for reachability analysis (stack variables, global variables, registers)

**Live objects**: Objects reachable from roots

**Garbage**: Objects not reachable from roots (can be freed)

**GC cycle**: One complete garbage collection run

**Stop-the-world**: Pausing program execution during GC

### Three Main Approaches

#### 1. Reference Counting

Each object tracks how many references point to it. When count reaches zero, the object is freed immediately.

**Implementation:**

```go
type RefCountedObject struct {
    data     interface{}
    refCount int
    refs     []*RefCountedObject  // objects this references
}

type RefCountGC struct {
    objects []*RefCountedObject
}

func (gc *RefCountGC) Allocate(data interface{}) *RefCountedObject {
    obj := &RefCountedObject{
        data:     data,
        refCount: 1,
        refs:     []*RefCountedObject{},
    }
    gc.objects = append(gc.objects, obj)
    return obj
}

func (gc *RefCountGC) Retain(obj *RefCountedObject) {
    if obj != nil {
        obj.refCount++
    }
}

func (gc *RefCountGC) Release(obj *RefCountedObject) {
    if obj == nil {
        return
    }
    
    obj.refCount--
    
    if obj.refCount == 0 {
        // Release references to other objects
        for _, ref := range obj.refs {
            gc.Release(ref)
        }
        
        // Free this object
        gc.free(obj)
    }
}

func (gc *RefCountGC) free(obj *RefCountedObject) {
    // Remove from objects list
    for i, o := range gc.objects {
        if o == obj {
            gc.objects = append(gc.objects[:i], gc.objects[i+1:]...)
            break
        }
    }
    // In real implementation, would free actual memory
}

// Usage in your VM
func (vm *VM) storeVariable(name string, obj *RefCountedObject) {
    // Release old value if exists
    if oldObj, exists := vm.variables[name]; exists {
        vm.gc.Release(oldObj)
    }
    
    // Retain new value
    vm.gc.Retain(obj)
    vm.variables[name] = obj
}
```

**Advantages:**
- Immediate reclamation (no pauses)
- Simple to implement
- Predictable overhead

**Disadvantages:**
- Cannot handle reference cycles (A → B → A)
- Every pointer operation has overhead
- Memory overhead (reference count per object)

**Used by:** Python (with cycle detector), Swift, Objective-C, PHP

#### 2. Mark-and-Sweep

Periodically trace all reachable objects from roots, then free everything else.

**Algorithm:**
1. **Mark Phase**: Start from roots, mark all reachable objects
2. **Sweep Phase**: Free all unmarked objects

**Implementation:**

```go
type MSObject struct {
    data   interface{}
    marked bool
    refs   []*MSObject  // objects this references
}

type MarkSweepGC struct {
    objects []*MSObject
    roots   []*MSObject  // stack, globals
}

func NewMarkSweepGC() *MarkSweepGC {
    return &MarkSweepGC{
        objects: []*MSObject{},
        roots:   []*MSObject{},
    }
}

func (gc *MarkSweepGC) Allocate(data interface{}) *MSObject {
    obj := &MSObject{
        data:   data,
        marked: false,
        refs:   []*MSObject{},
    }
    gc.objects = append(gc.objects, obj)
    return obj
}

func (gc *MarkSweepGC) AddRoot(obj *MSObject) {
    gc.roots = append(gc.roots, obj)
}

func (gc *MarkSweepGC) RemoveRoot(obj *MSObject) {
    for i, root := range gc.roots {
        if root == obj {
            gc.roots = append(gc.roots[:i], gc.roots[i+1:]...)
            break
        }
    }
}

// Main GC function
func (gc *MarkSweepGC) Collect() {
    // Mark phase
    for _, root := range gc.roots {
        gc.mark(root)
    }
    
    // Sweep phase
    gc.sweep()
}

func (gc *MarkSweepGC) mark(obj *MSObject) {
    if obj == nil || obj.marked {
        return
    }
    
    obj.marked = true
    
    // Recursively mark all referenced objects
    for _, ref := range obj.refs {
        gc.mark(ref)
    }
}

func (gc *MarkSweepGC) sweep() {
    newObjects := []*MSObject{}
    
    for _, obj := range gc.objects {
        if obj.marked {
            // Keep object, reset mark for next collection
            obj.marked = false
            newObjects = append(newObjects, obj)
        } else {
            // Object is garbage, free it
            // In real implementation, would actually free memory
        }
    }
    
    gc.objects = newObjects
}

// Integration with VM
type VMWithGC struct {
    stack     []*MSObject
    variables map[string]*MSObject
    gc        *MarkSweepGC
}

func (vm *VMWithGC) collectGarbage() {
    // Add stack to roots
    vm.gc.roots = []*MSObject{}
    for _, obj := range vm.stack {
        vm.gc.AddRoot(obj)
    }
    
    // Add globals to roots
    for _, obj := range vm.variables {
        vm.gc.AddRoot(obj)
    }
    
    // Run collection
    vm.gc.Collect()
}
```

**Advantages:**
- Handles cycles naturally
- No per-pointer overhead
- Simple conceptually

**Disadvantages:**
- Stop-the-world pauses
- Unpredictable performance
- Memory fragmentation

**Used by:** Go, Java, C#, JavaScript, Ruby

#### 3. Copying/Generational Collection

Divide heap into regions and copy live objects between them. Optimize based on the observation that most objects die young.

**Generational Hypothesis:**
- Most objects die young
- Objects that survive become long-lived

**Strategy:**
- Young generation: frequent, fast collections
- Old generation: rare, slower collections

**Basic Copying Collector:**

```go
type Space struct {
    objects []*Object
    size    int
    used    int
}

type CopyingGC struct {
    fromSpace *Space
    toSpace   *Space
    roots     []*Object
}

func (gc *CopyingGC) Collect() {
    // Copy live objects from fromSpace to toSpace
    for _, root := range gc.roots {
        gc.copy(root)
    }
    
    // Swap spaces
    gc.fromSpace, gc.toSpace = gc.toSpace, gc.fromSpace
    
    // Clear new fromSpace
    gc.fromSpace.objects = []*Object{}
    gc.fromSpace.used = 0
}

func (gc *CopyingGC) copy(obj *Object) *Object {
    if obj.forwarded {
        return obj.forwardingAddress
    }
    
    // Copy object to toSpace
    newObj := gc.allocateInToSpace(obj.data)
    
    // Set forwarding pointer
    obj.forwarded = true
    obj.forwardingAddress = newObj
    
    // Copy references
    for _, ref := range obj.refs {
        newRef := gc.copy(ref)
        newObj.refs = append(newObj.refs, newRef)
    }
    
    return newObj
}
```

**Advantages:**
- Eliminates fragmentation
- Fast allocation (bump pointer)
- Separates short/long-lived objects

**Disadvantages:**
- Complex implementation
- Requires 2x memory
- Pointer updates needed

**Used by:** Modern JVM (G1GC, ZGC), V8 (JavaScript)

### When to Trigger GC

Different strategies for determining when to run garbage collection:

**1. Allocation Threshold**
```go
if gc.heapSize > gc.maxHeapSize {
    gc.Collect()
}
```

**2. Allocation Count**
```go
gc.allocationCount++
if gc.allocationCount > gc.threshold {
    gc.Collect()
    gc.allocationCount = 0
}
```

**3. Time-Based**
```go
if time.Since(gc.lastCollection) > gc.interval {
    gc.Collect()
}
```

**4. Heuristic (adaptive)**
```go
// Collect when heap usage exceeds percentage
if float64(gc.used) / float64(gc.total) > 0.75 {
    gc.Collect()
}
```

### GC Performance Considerations

**Throughput**: Percentage of time spent in application vs GC
```
Throughput = (AppTime / (AppTime + GCTime)) * 100%
```

**Latency**: Pause time during GC
- Low latency: < 10ms pauses
- High latency: > 100ms pauses

**Memory overhead**: Extra memory for GC bookkeeping
- Reference counting: 4-8 bytes per object
- Mark-and-sweep: 1 bit per object
- Copying: 2x total memory

**Trade-offs:**
- Frequent small collections → low latency, high overhead
- Rare large collections → high latency, low overhead

### Write Barriers

When using advanced GC (generational, concurrent), need to track pointer writes:

```go
func (vm *VM) writePointer(obj *Object, field string, value *Object) {
    // Update the field
    obj.fields[field] = value
    
    // Write barrier: record old→young pointer
    if gc.isOld(obj) && gc.isYoung(value) {
        gc.rememberSet.Add(obj)
    }
}
```

Write barriers add overhead to every pointer write but enable more sophisticated GC strategies.

### Concurrent and Incremental GC

**Concurrent GC**: Run GC in parallel with application
- More complex
- Requires synchronization
- Reduces pause times

**Incremental GC**: Spread GC work across multiple small steps
- Interleave GC with application
- Lower peak latency
- More total overhead

### Practical Recommendations

**For learning/prototypes:**
- Start without GC (manual management)
- Add reference counting if needed (simplest)

**For scripting languages:**
- Mark-and-sweep (handles cycles, reasonable performance)

**For high-performance systems:**
- Generational collector (best throughput)
- Concurrent collector (low latency)

**For real-time systems:**
- Reference counting (predictable timing)
- Or carefully tuned incremental GC

### Debugging GC

Common issues:

**Memory leaks with GC:**
- Forgotten references in collections
- Global variables holding objects
- Listeners/callbacks not unregistered

**GC pause problems:**
- Too much live data
- Too frequent collections
- Inefficient marking algorithm

**Tools:**
- Heap dumps
- Allocation profiling
- GC logs/metrics

### Resources for GC

- "The Garbage Collection Handbook" by Jones, Hosking, Moss
- "Baby's First Garbage Collector" tutorial
- Go GC source code (readable implementation)
- JVM GC tuning guides
- "Understanding Java Garbage Collection" series

### Summary

Garbage collection is a deep topic. The basic approaches are:

1. **Reference counting** - simple, immediate, can't handle cycles
2. **Mark-and-sweep** - handles cycles, stop-the-world pauses
3. **Copying/generational** - complex, best performance

For your first language, either skip GC (manual management) or implement simple mark-and-sweep. You can always add more sophisticated GC later.

---

## Other Advanced Topics (Not Covered)

Building a production language involves many more considerations:

**Type Systems**
- Type inference
- Generics/parametric polymorphism
- Subtyping and variance
- Dependent types

**Advanced Features**
- Closures and lexical scope
- Coroutines/async-await
- Pattern matching
- Macros and metaprogramming
- Module systems

**Optimization**
- Constant folding
- Dead code elimination
- Inlining
- Loop optimizations
- Escape analysis

**Runtime Systems**
- Exception handling
- Stack unwinding
- Reflection
- Foreign function interface (FFI)

**Tooling**
- Debuggers
- Profilers
- Language servers (LSP)
- Package managers
- Build systems

**Concurrency**
- Threading models
- Synchronization primitives
- Memory models
- Data race detection

Each of these topics could be its own guide. Focus on getting the basics working first, then add features incrementally as you learn.

---

## Final Notes

Building a programming language is one of the most rewarding projects in computer science. You'll deeply understand:

- How computers execute code
- Why languages have certain features
- Performance implications of design choices
- The entire software stack

Start small. Build a calculator. Add variables. Add functions. Add types. Each step teaches you something new.

The language in this guide is complete and executable. Use it as a foundation. Modify it. Break it. Rebuild it. That's how you learn.

Good luck building your language.
