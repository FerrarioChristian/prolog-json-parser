# SWI-Prolog JSON Parser & Serializer

A dependency-free JSON parser, serializer, and querying engine implemented from scratch in **SWI-Prolog**. The project demonstrates the application of logic programming paradigms to text parsing, leveraging Prolog's declarative term unification, the univ operator (`=..`), and recursive clause resolution.

Developed for the **Programming Languages course** (*Linguaggi di Programmazione*) at the **University of Milano-Bicocca**.

---

## Architectural Overview & Term Structure

The parser leverages Prolog's internal term-parsing engine (`term_string/2`) and decomposes expressions using the univ operator (`=..`). Unparsed token sequences (such as commas for lists and colons for key-value pairs) are transformed into structured Prolog compound terms:

```mermaid
flowchart TD
    STR["Raw JSON String / File"] --> TERM["Prolog Term Representation<br/>(via term_string/2)"]
    TERM --> UNIV["Structural Unification (=..)<br/>(Unpack ',' and ':' Operators)"]
    UNIV --> EVAL{"Structural Root Tag"}
    EVAL -- Object --> PROLOG_OBJ["jsonobj([('key', Value), ...])"]
    EVAL -- Array --> PROLOG_ARR["jsonarray([Elem1, Elem2, ...])"]
    
    PROLOG_OBJ & PROLOG_ARR --> ACCESS["jsonaccess/3<br/>(Recursive Unification Query)"]
    PROLOG_OBJ & PROLOG_ARR --> DUMP["jsondump/2<br/>(Serialize Back to File)"]
```

### Internal Compound Terms:
- **JSON Object:** Evaluated as a compound term wrapping a list of key-value pairs:
  ```prolog
  jsonobj([("name", "Christian"), ("age", 24)])
  ```
- **JSON Array:** Evaluated as a compound term wrapping a list of elements:
  ```prolog
  jsonarray(["developer", "analyst", 42])
  ```

---

## Predicate Reference

| Predicate | Arity | Description |
|---|---|---|
| `jsonparse/2` | `jsonparse(+JSONString, -ParsedTerm)` | Ingests a JSON string or atom and unifies `ParsedTerm` with the evaluated AST |
| `jsonread/2` | `jsonread(+FileName, -ParsedTerm)` | Reads file contents from disk and evaluates the resulting JSON structure |
| `jsondump/2` | `jsondump(+ParsedTerm, +FileName)` | Recursively serializes a `jsonobj` or `jsonarray` back into formatted JSON on disk |
| `jsonaccess/3` | `jsonaccess(+JSONTerm, +PathOrField, -Result)` | Unifies `Result` with the value found at the specified field key or array index |

---

## Getting Started

### Prerequisites
- **[SWI-Prolog](https://www.swi-prolog.org/)** (v8.0 or higher recommended).

### Running in SWI-Prolog REPL

1. **Clone the repository:**
   ```bash
   git clone https://github.com/FerrarioChristian/prolog-json-parser.git
   cd prolog-json-parser
   ```

2. **Launch SWI-Prolog with the source file:**
   ```bash
   swipl -s jsonparse.pl
   ```

3. **Parse a JSON String:**
   ```prolog
   ?- jsonparse("{\"title\": \"Engineer\", \"level\": 5, \"skills\": [\"Go\", \"Rust\", \"Prolog\"]}", Result).
   % Result = jsonobj([("title", "Engineer"), ("level", 5), ("skills", jsonarray(["Go", "Rust", "Prolog"]))]).
   ```

4. **Query Nested Attributes with `jsonaccess/3`:**
   ```prolog
   ?- jsonparse("{\"user\": {\"name\": \"Christian\", \"id\": 886230}}", Data),
      jsonaccess(Data, ["user", "name"], Value).
   % Value = "Christian".
   ```

5. **Serialize to File:**
   ```prolog
   ?- Data = jsonobj([("status", "success"), ("code", 200)]),
      jsondump(Data, "output.json").
   % Successfully writes valid JSON formatting to output.json
   ```

---

## Status & Disclaimer

> [!NOTE]
> **Academic Project — Completed & Archived.**
> Developed for the Programming Languages course at the University of Milano-Bicocca. Preserved as an example of declarative parsing and logic programming in SWI-Prolog.

