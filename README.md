<!---
{
  "id": "ed11d6bf-81e7-49fc-b79d-6757d4152259",
  "teaches": "Cpp: nlohmann::json - Parsing, Access, Type Checks and Exceptions",
  "depends_on": [
    "0be18af8-da4b-4f82-810c-23e7866a15cd"
  ],
  "author": "Stephan Bökelmann",
  "first_used": "2026-11-27",
  "keywords": [
    "C++",
    "JSON",
    "nlohmann/json",
    "parse",
    "dump",
    "at",
    "contains",
    "value",
    "type checks",
    "exceptions",
    "parse_error",
    "type_error",
    "out_of_range",
    "FetchContent",
    "g++"
  ]
}
--->

# Cpp: nlohmann::json - Parsing, Access, Type Checks and Exceptions

> In this exercise you parse JSON from strings and files with `nlohmann::json`, write it back with `dump`, read values with `operator[]`, `at`, `value` and `contains`, ask for the type of a value, and provoke and catch the three exceptions you will meet most often: `parse_error`, `type_error` and `out_of_range`. No `sudo` is required.

## Introduction

**Serialization** turns objects in memory into a stream of bytes or characters that can be stored in a file or sent over a network. **Deserialization** is the way back. JSON (JavaScript Object Notation) is a text format for this purpose: it knows objects (`{"key": value}`), arrays (`[1, 2, 3]`), strings, numbers, `true`/`false` and `null`, and nothing else.

The library [nlohmann/json](https://github.com/nlohmann/json) represents every JSON value as one C++ type, `nlohmann::json`. A `json` object can hold a JSON object, array, string, boolean, number or `null` (plus binary data for the binary formats the library also supports), and it can change its type at run time. Reading and writing is done with these functions:

| Task | Function |
|---|---|
| text to `json` | `json::parse(text)`, `json::parse(stream)`, `stream >> j` |
| `json` to text | `j.dump()` (compact), `j.dump(4)` (indented), `stream << j` |
| read a value | `j["key"]`, `j.at("key")`, `j.value("key", default)` |
| ask first | `j.contains("key")`, `j.is_number()`, `j.is_string()`, `j.is_array()`, `j.is_null()` |
| convert to a C++ type | `j.get<int>()`, `j.get<std::string>()`, or an implicit conversion |

In the earlier exercise on `nlohmann::json` with FetchContent you built and printed a document. Here you concentrate on **reading** data that you did not write yourself, and on what happens when it is not as you expected. Real input is broken now and then, so the error paths matter as much as the happy path.

You need `cmake` (3.16 or newer), `make`, `g++` and network access for the configure step: `FetchContent` downloads the library into the build directory.

### 1.1) Further Readings and Other Sources

* [nlohmann/json: documentation](https://json.nlohmann.me)
* [nlohmann/json: element access](https://json.nlohmann.me/features/element_access/)
* [nlohmann/json: exceptions](https://json.nlohmann.me/home/exceptions/)
* [JSON specification (json.org)](https://www.json.org/json-en.html)
* [STEMgraph: Using nlohmann::json with CMake and FetchContent](https://github.com/STEMgraph/0be18af8-da4b-4f82-810c-23e7866a15cd)
* [STEMgraph: CMake: Use your own Library with Fetch Content](https://github.com/STEMgraph/76bd92a3-ba4d-4048-aa73-a0be33492c58)

## Tasks

### Task 1: Project and a first parse

```bash
mkdir -p ~/json-access/src && cd ~/json-access
```

```cmake
# file: CMakeLists.txt
cmake_minimum_required(VERSION 3.16)
project(JsonAccess VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)
FetchContent_Declare(
  json
  GIT_REPOSITORY https://github.com/nlohmann/json.git
  GIT_TAG v3.12.0
)
FetchContent_MakeAvailable(json)

# one small program per task: add_demo(<name>) builds src/<name>.cpp
function(add_demo name)
  add_executable(${name} src/${name}.cpp)
  target_link_libraries(${name} PRIVATE nlohmann_json::nlohmann_json)
  target_compile_options(${name} PRIVATE -Wall -Wextra)
endfunction()

add_demo(parse)
```

`add_demo(parse)` builds the program `src/parse.cpp` and links it to the library. For the next tasks you only add one more `add_demo(...)` line each. Create the input file `people.json`, which the program reads:

```json
[
  {"name": "Ada Lovelace", "born": 1815, "skills": ["mathematics", "programming"]},
  {"name": "Alan Turing", "born": 1912, "skills": ["logic", "cryptanalysis"]},
  {"name": "Grace Hopper", "born": 1906, "skills": ["compilers"], "rank": "Rear Admiral"}
]
```

Then the program:

```c++
// file: src/parse.cpp
#include <fstream>
#include <iostream>
#include <string>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

int main(int argc, char** argv) {
    // 1) deserialize from a string
    json a = json::parse(R"({"name": "Ada Lovelace", "born": 1815, "skills": ["mathematics", "programming"]})");
    std::cout << a.dump() << "\n";
    std::cout << a.dump(2) << "\n";

    // 2) deserialize from a file
    std::string path = argc > 1 ? argv[1] : "people.json";
    std::ifstream in(path);
    if (!in.is_open()) {
        std::cerr << "cannot open " << path << "\n";
        return 1;
    }
    json people = json::parse(in);
    std::cout << path << " holds " << people.size() << " entries\n";

    // 3) serialize to a file
    std::ofstream out("people_copy.json");
    out << people.dump(4) << "\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/parse
```

You see the same document twice: first compact (`dump()`), then indented with two spaces (`dump(2)`). Look at the order of the keys: `born` comes before `name`, although the input had `name` first. `nlohmann::json` stores objects in a `std::map`, so keys come out **sorted**. A second type, `nlohmann::ordered_json`, keeps the insertion order. Replace `json` by `nlohmann::ordered_json` in the first line of `main` and run again. Which of the two do you want for a configuration file that people read and edit?

Check the file that was written, `people_copy.json`, and compare it with `people.json` using `diff`. Which differences are only formatting?

### Task 2: A file that does not exist

Run the program with a file name that does not exist:

```bash
./build/parse nofile.json; echo "exit $?"
```

The program prints `cannot open nofile.json` and exits with status 1, because it checks `in.is_open()`. Now comment out the `if (!in.is_open()) { ... }` block, rebuild and run again. The program terminates with an uncaught `json.exception.parse_error.101` ("attempting to parse an empty input"): a stream that failed to open looks to the parser like an empty input, and the message does not mention the file. **Always check that the stream is open** before you parse it. Put the check back.

### Task 3: Access, defaults and type checks

Add `add_demo(access)` to `CMakeLists.txt` (below `add_demo(parse)`) and create this program:

```c++
// file: src/access.cpp
#include <iostream>
#include <string>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

int main() {
    json j = json::parse(R"({
        "name": "Ada Lovelace",
        "born": 1815,
        "height": 1.65,
        "active": false,
        "skills": ["mathematics", "programming"],
        "address": { "city": "London", "zip": null }
    })");

    // reading
    std::cout << "name  : " << j["name"] << "\n";
    std::string name = j["name"].get<std::string>();
    int born = j["born"];
    std::cout << name << " was born in " << born << "\n";
    std::cout << "skill : " << j.at("skills").at(1) << "\n";
    std::cout << "city  : " << j["address"]["city"] << "\n";

    // asking before reading
    std::cout << std::boolalpha;
    std::cout << "contains(\"born\")    : " << j.contains("born") << "\n";
    std::cout << "contains(\"email\")   : " << j.contains("email") << "\n";
    std::cout << "value(\"email\", \"-\") : " << j.value("email", "-") << "\n";

    // type checks
    std::cout << "born is integer     : " << j["born"].is_number_integer() << "\n";
    std::cout << "height is float     : " << j["height"].is_number_float() << "\n";
    std::cout << "zip is null         : " << j["address"]["zip"].is_null() << "\n";
    std::cout << "skills is array     : " << j["skills"].is_array()
              << ", size " << j["skills"].size() << "\n";
    std::cout << "address type        : " << j["address"].type_name() << "\n";

    // iteration
    for (auto& [key, val] : j.items())
        std::cout << key << " -> " << val.type_name() << "\n";
    for (const auto& s : j["skills"])
        std::cout << "  skill: " << s.get<std::string>() << "\n";

    // modification
    j["skills"].push_back("poetry");
    j["email"] = "ada@example.org";
    j.erase("height");
    std::cout << j.dump() << "\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/access
```

Compare the lines with the code. Things to look for:

* `j["name"]` prints with quotation marks, because it is a `json` value, not a `std::string`. `get<std::string>()` gives you the plain C++ string.
* `j.at("skills").at(1)` and `j["skills"][1]` read the same element. The difference shows up for missing data, see Task 5.
* `value("email", "-")` returns a default instead of failing when the key is missing. `contains` answers only yes or no.
* The type checks distinguish `is_number_integer()` (`1815`) from `is_number_float()` (`1.65`). Both are of `type_name()` `number`. A value written as `3.0` is a float, not an integer.
* `items()` iterates over an object and gives key and value. A range-based `for` over an array gives the elements.

Change the program: add a second address with `"zip": 12345`, and write a loop that prints `zip is a number` or `zip is null` depending on the type.

### Task 4: Reading a list of people

Extend `parse.cpp` (or write a new program, add a new `add_demo` line for it) so that it reads `people.json` and prints, for each person, the name, the year of birth and the number of skills. Use `value("rank", "none")` for the optional field `rank`. The expected output for the file from Task 1:

```
Ada Lovelace (1815), 2 skills, rank: none
Alan Turing (1912), 2 skills, rank: none
Grace Hopper (1906), 1 skills, rank: Rear Admiral
```

Hint: `for (const auto& p : people)` visits every element, and `p["skills"].size()` is the count.

### Task 5: Exceptions

Add `add_demo(errors)` and create:

```c++
// file: src/errors.cpp
#include <functional>
#include <iostream>
#include <string>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

void attempt(const std::string& label, const std::function<void()>& f) {
    std::cout << "--- " << label << "\n";
    try {
        f();
    } catch (const json::parse_error& e) {
        std::cout << "parse_error " << e.id << ": " << e.what() << "\n";
    } catch (const json::type_error& e) {
        std::cout << "type_error " << e.id << ": " << e.what() << "\n";
    } catch (const json::out_of_range& e) {
        std::cout << "out_of_range " << e.id << ": " << e.what() << "\n";
    } catch (const json::exception& e) {
        std::cout << "other json exception " << e.id << ": " << e.what() << "\n";
    }
}

int main() {
    json j = json::parse(R"({"name": "Ada", "born": 1815, "skills": ["a", "b"]})");

    attempt("trailing comma", [] { json r = json::parse(R"({"a": 1,})"); (void)r; });
    attempt("empty input", [] { json r = json::parse(""); (void)r; });
    attempt("missing key", [&] { j.at("email"); });
    attempt("index too large", [&] { j["skills"].at(5); });
    attempt("wrong type: string from number", [&] { std::string s = j["born"]; });
    attempt("wrong type: number from string", [&] { int i = j["name"].get<int>(); (void)i; });
    attempt("operator[] with string on array", [&] { j["skills"]["x"]; });

    // no exception: ask first
    std::cout << "--- without exceptions\n";
    json bad = json::parse("{oops", nullptr, false);
    std::cout << "discarded: " << std::boolalpha << bad.is_discarded() << "\n";
    std::cout << "accept(\"[1,2]\"): " << json::accept("[1,2]")
              << ", accept(\"[1,2\"): " << json::accept("[1,2") << "\n";
    std::cout << "email or default: " << j.value("email", "none") << "\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/errors
```

The output contains one line per failed access. Match them to the causes:

| Exception | id | Cause in this program |
|---|---|---|
| `parse_error` | 101 | the text is not valid JSON (trailing comma, empty input) |
| `out_of_range` | 401 | array index too large (`at(5)` on two elements) |
| `out_of_range` | 403 | key not found (`at("email")`) |
| `type_error` | 302 | the value has another type than requested (`std::string` from a number) |
| `type_error` | 305 | an operation that does not fit the type (`["x"]` on an array) |

All of them derive from `nlohmann::json::exception`, so one `catch (const json::exception& e)` is enough when you do not care about the difference. `e.what()` already contains the id. The `catch` blocks are ordered from the specific to the general one, as for every exception hierarchy.

The last block shows how to avoid exceptions: `json::parse(text, nullptr, false)` does not throw but returns a *discarded* value (`is_discarded()`), `json::accept(text)` only asks whether a text is valid JSON, and `value(...)` returns a default. Which of these would you use for a configuration file where a broken file should stop the program with a clear message, and which for a stream of messages from a network where broken ones are simply skipped?

### Task 6: Two pitfalls of `operator[]`

Create a throwaway file `pitfall.cpp` outside the project and compile it by hand against the library that CMake downloaded:

```c++
#include <iostream>
#include <nlohmann/json.hpp>
using json = nlohmann::json;
int main() {
    json j = {{"a", 1}};
    j["typo"];
    std::cout << "after non-const []: " << j.dump() << "\n";
    const json& c = j;
    std::cout << c["missing"] << "\n";
}
```

```bash
g++ -std=c++17 -Ibuild/_deps/json-src/include pitfall.cpp -o pitfall
./pitfall; echo "exit $?"
```

The first output line shows `{"a":1,"typo":null}`: on a non-constant `json`, `operator[]` with a missing key **creates** the entry with the value `null`. A typo in a read access silently changes your document. On a `const json`, `operator[]` with a missing key has no valid behaviour: the library has an `assert` for it, so the Debug-style build above aborts (exit status 134). Without assertions (`-DNDEBUG`) the behaviour is undefined. Use `at()` or `contains()` when the key may be missing. Remember from the build type exercise what `NDEBUG` does.

### Task 7 (optional): JSON Pointer and JSON Patch

Add `add_demo(pointer)` and create:

```c++
// file: src/pointer.cpp
#include <iostream>
#include <nlohmann/json.hpp>

using json = nlohmann::json;
using namespace nlohmann::literals;

int main() {
    json doc = R"({"a": {"b": 1}, "arr": [1, 2, 3]})"_json;

    // JSON Pointer (RFC 6901)
    std::cout << doc.at("/a/b"_json_pointer) << "\n";
    std::cout << doc["/arr/2"_json_pointer] << "\n";

    // JSON Patch (RFC 6902)
    json patch = R"([
        {"op": "replace", "path": "/a/b", "value": 42},
        {"op": "add",     "path": "/arr/-", "value": 4},
        {"op": "remove",  "path": "/arr/0"}
    ])"_json;
    json patched = doc.patch(patch);
    std::cout << patched.dump() << "\n";

    // JSON Merge Patch (RFC 7396): null removes a key
    json merged = doc;
    merged.merge_patch(R"({"a": {"b": null}, "x": 1})"_json);
    std::cout << merged.dump() << "\n";

    // flatten turns a document into pointer/value pairs
    std::cout << doc.flatten().dump() << "\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/pointer
```

A **JSON Pointer** (`/a/b`, `/arr/2`) names one value in a document by its path. A **JSON Patch** is a list of operations (`add`, `remove`, `replace`, ...) on such paths, and a **Merge Patch** describes the change as a document in which `null` means "remove". Compare the output with the code and explain why `/arr/-` appends to an array.

## Questions

- What is the difference between serialization and deserialization, and why is JSON a good format for a configuration file?
- Why does `j["name"]` print with quotation marks, and how do you get a plain `std::string`?
- Why are the keys in the output of `dump()` sorted, and which type keeps the order of insertion?
- What is the difference between `operator[]`, `at()` and `value()` when the key is missing?
- Which exception do you get for an invalid text, for a missing key and for a value of the wrong type? Which base class do they share?
- Why must you check `is_open()` before you parse an `std::ifstream`, and what do you see when you do not?
- What does `operator[]` do on a non-constant `json` for a key that does not exist, and why is this dangerous?
- What is a JSON Pointer, and what is it good for?

## Advice

Treat every JSON document that comes from outside as untrusted: it can be invalid, it can lack keys, and values can have another type than you assume. Parse inside a `try` block (or with `allow_exceptions = false`), ask with `contains` or `value` before you read optional data, and prefer `at()` to `operator[]` for reading. Use `operator[]` mainly for writing. Catch `json::exception` at the place where you can do something sensible about it, usually where the file is read, and print `e.what()`: the message names the problem and often its position. In the next exercise you will convert JSON directly into your own C++ types, which moves most of this checking into one place.
