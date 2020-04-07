

# 1 Get Class Path

A class path is List<ClassPathEntry>

```
ClassPathEntry:
  Path jar
  Artifact artifact (optional)
```

# 2. Get References


# 3. Validate the References




# 4. Get Linkage Errors

Linkage errors are `Multimap<SymbolProblem, ClassFile>`

```
SymbolProblem:
  Symbol  symbol  (ClassSymbol, MethodSymbol, or FieldSymbol)
  ClassFile containingClass  (nullable)
  ErrorType errorType
```

```
ClassFile:
  ClassPathEntry classPathEntry
  String binaryName
```
