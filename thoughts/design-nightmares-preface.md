- [GoTo top](../index.html)
- [GoTo index](./index.html)
- [GoTo Next](./design-nightmares.html)


# Nightmares of design and coding fails - Preface

## The intention

In 20 years of designing test automation and designing test cases at every level, and after 33 years of development in different languages, I saw many pieces of code being critical or real nightmares for a developer. A good high-level design is senseless if the transformation to code is not clean because, with unclean code, the entire service or application has high entropy and many pitfalls, even for someone new to the project. That is also why most projects have coding rules designed to produce high-quality code. I do not intend to finger-point. For sure, I also produced not-so-good code. But that is why every developer should reflect on how they express things in code. 

## The importance of variable and aggregate initialization

The first thing I learned through experience is that a clean initialization of variables and aggregates is necessary to write high-quality code. If the initialization fails, the results are often unpredictable. The worst-case scenario is that, with a wrong initialization, the program runs 1 time bad and ten times good. This can be especially the case in parallel execution. Parallel execution is a must in most modern projects, so this will be the second point. How to handle parallelism, especially with I/O and state-changing operations.

### Here are examples in Java, C, C++, and Python of correct and incorrect initialization that is not detected during the compile step

**Java good**

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class GoodJavaInit {
    private static final int ROWS = 2;
    private static final int COLS = 2;
    private static final String DEFAULT_CELL = "";

    public static void main(String[] args) {
        /* 1. Size via constants and populate every row cleanly using .length */
        String[][] table = new String[ROWS][COLS];
        for (int r = 0; r < table.length; r++) {
            Arrays.fill(table[r], DEFAULT_CELL);
        }

        /* Safe: table.length() is guaranteed to be 0 */
        int len = table.length();

        /* 2. Wrap List.of(...) in a mutable ArrayList when resizing is needed */
        List<String> items = new ArrayList<>(List.of("A", "B"));
        items.add("C");

        System.out.println("Len: " + len + ", Items: " + items);
    }
}

```

**Java bad**

```java
import java.util.Arrays;
import java.util.List;

public class BadJavaInit {
    public static void main(String[] args) {
        /* BUG 1: Every cell in a new String[][] is null, NOT "" */
        String[][] table = new String;

        /* Throws NullPointerException at runtime! */
        int len = table.length();

        /* BUG 2: Arrays.asList creates an unresizable list */
        List<String> items = Arrays.asList("A", "B");
        items.add("C"); // Throws UnsupportedOperationException at runtime!
    }
}

```
**Python good**

```python

from typing import Final

ROWS: Final[int] = 3
COLS: Final[int] = 3
DEFAULT_CELL: Final[str] = ""

def good_python_init(new_tag: str, tags: list[str] | None = None) -> None:
    # 1. Allocate a fresh list per call when None is passed
    active_tags: list[str] = [] if tags is None else list(tags)
    active_tags.append(new_tag)

    # 2. List comprehension builds distinct inner lists for every row
    matrix: list[list[str]] = [
        [DEFAULT_CELL for _ in range(COLS)] for _ in range(ROWS)
    ]
    matrix = "X"  # Only modifies row 0, col 0

    print("Tags:", active_tags, "| Matrix:", matrix)

good_python_init("first")
good_python_init("second")  # Tags cleanly contains ['second']


```

**Python bad**

```python
def bad_python_init(new_tag: str, tags: list[str] = []) -> None:
    # BUG 1: Default list is shared across every call to this function
    tags.append(new_tag)

    # BUG 2: Shallow multiplication creates 3 aliases to the SAME inner list
    matrix = [[""] * 3] * 3
    matrix = "X"  # Overwrites column 0 in ALL 3 rows!

    print("Tags:", tags, "| Matrix:", matrix)

bad_python_init("first")
bad_python_init("second")  # Tags now contains ['first', 'second']!

```

**C good**

```c
#include <stdio.h>
#include <string.h>

#define ROWS 2
#define COLS 2
#define CODE_BUF_SIZE 5

void good_c_init(void) {
    /* 1. Let the compiler size the buffer automatically (+1 for '\0') */
    char code[] = "ABCD";

    /* Or use a named constant + safe bounded copy with guaranteed '\0' */
    char safe_code[CODE_BUF_SIZE] = {0};
    strncpy(safe_code, "ABCD", sizeof(safe_code) - 1);

    /* 2. Zero-initialize the entire 2D array and iterate using constants */
    int matrix[ROWS][COLS] = {0};

    for (size_t r = 0; r < ROWS; ++r) {
        for (size_t c = 0; c < COLS; ++c) {
            matrix[r][c] = (int)(r * COLS + c);
        }
    }
    printf("Code: %s | Cell: %d\n", code, matrix);
}

```

**C bad**

```c
#include <stdio.h>
#include <string.h>

void bad_c_init(void) {
    /* BUG 1: 4 chars in a 4-byte buffer -> NO '\0' terminator! */
    char code = "ABCD";

    /* BUG 2: Uninitialized 2D array contains random stack bytes */
    int matrix;

    /* printf reads past 'code' into adjacent stack memory until it hits a random 0 */
    printf("Code: %s | Cell: %d\n", code, matrix);
}

```
**C++ good**

```c++

#include <array>
#include <iostream>
#include <string>
#include <vector>

constexpr size_t GRID_ROWS = 3;
constexpr size_t GRID_COLS = 3;

void good_cpp_init() {
    /* 1. Empty braces {} value-initialize every nested element to 0 */
    std::array<std::array<int, GRID_COLS>, GRID_ROWS> grid{};

    /* 2. Parentheses () invoke the (count, default_value) constructor */
    std::vector<int> counts(GRID_ROWS, 0);

    /* 3. Use .size() and range-based loops instead of magic numbers */
    for (size_t r = 0; r < grid.size(); ++r) {
        for (size_t c = 0; c < grid[r].size(); ++c) {
            grid[r][c] = 1;
        }
    }
    std::cout << grid + counts << "\n";
}

```

**C++ bad**

```c++
#include <array>
#include <iostream>
#include <string>
#include <vector>

void bad_cpp_init() {
    /* BUG 1: std::array elements are uninitialized stack garbage */
    std::array<std::array<int, 3>, 3> grid;

    /* BUG 2: Braces {} create a 2-element vector {3, 0}, NOT 3 zeros! */
    std::vector<int> counts{3, 0};

    /* Out-of-bounds read/write (Undefined Behavior, zero warnings) */
    std::cout << grid + counts << "\n";
}

```

**REMARK:** Since functional languages are created in a way that every function and every assignment end in a new instance of the collections or other variables, some of the mistakes like in other languages can never happen. Instead, there are other sources of initialization errors. To show that, here are good and bad examples for Clojure and Haskell:

**Clojure good**

```clojure

(def ^:const rows 3)
(def ^:const cols 3)
(def ^:const default-cell "")

(defrecord UserConfig [username roles])

;; Factory function enforces safe defaults instead of nil
(defn make-user-config
  ([username] (make-user-config username []))
  ([username roles] (->UserConfig (or username "") (vec roles))))

(defn good-clojure-init []
  ;; 1. Use (repeatedly ...) to invoke (atom default-cell) freshly for EVERY cell
  ;;    (Or better: use pure immutable vectors without atoms at all!)
  (let [grid (vec (repeatedly rows #(vec (repeatedly cols (fn [] (atom default-cell))))))]
    (reset! (get-in grid [0 0]) "X")
    ;; Only [0 0] is "X"; all other cells remain ""
    (println "Clean grid:" (mapv #(mapv deref %) grid)))

  ;; 2. Factory guarantees :roles is an empty vector [] and bounds are checked via (count ...)
  (let [cfg (make-user-config "alice")
        name-str (:username cfg)
        safe-end (min 10 (count name-str))]
    (println "Role count:" (count (:roles cfg))
             "Safe slice:" (subs name-str 0 safe-end))))

```

**Clojure bad**

_Clojure compiles with zero errors or warnings when you accidentally share a single mutable atom across rows of a 2D grid, forget to realize a lazy sequence before side effects, or construct a record with missing keys (nil values)._

```clojure
(defrecord UserConfig [username roles])

(defn bad-clojure-init []
  ;; BUG 1: (repeat 3 (atom "")) evaluates (atom "") ONCE and repeats the SAME reference 3 times!
  (let [grid (vec (repeat 3 (vec (repeat 3 (atom "")))))]
    (reset! (get-in grid [0 0]) "X")
    ;; Every single cell in the entire 3x3 grid is now "X"!
    (println "Corrupted grid:" (mapv #(mapv deref %) grid)))

  ;; BUG 2: map->UserConfig silently leaves missing fields as nil (zero compiler warnings)
  (let [cfg (map->UserConfig {:username "alice"})]
    ;; Throws NullPointerException at runtime when trying to count or iterate roles!
    (println "Role count:" (count (:roles cfg)) "First char:" (subs (:username cfg) 0 10))))
    ;; Note: (subs "alice" 0 10) also throws StringIndexOutOfBoundsException at runtime!

```

**Haskell good**

```haskell
module GoodHaskellInit where

import Data.Array (Array, array, bounds, (!))
import Data.Maybe (fromMaybe)

rows :: Int
rows = 2

cols :: Int
cols = 2

defaultCell :: String
defaultCell = ""

data ServerConfig = ServerConfig
  { host :: String
  , port :: Int
  , tags :: [String]
  } deriving (Show)

-- 1. Smart constructor guarantees every field is initialized with valid defaults
defaultServerConfig :: String -> ServerConfig
defaultServerConfig h = ServerConfig
  { host = h
  , port = 8080
  , tags = []
  }

-- 2. Total helper to initialize a complete 2D array with no uninitialized indices
initGrid :: Int -> Int -> a -> Array (Int, Int) a
initGrid r c fillVal =
  let bnds = ((0, 0), (r - 1, c - 1))
  in array bnds [ ((i, j), fillVal) | i <- [0 .. r - 1], j <- [0 .. c - 1] ]

-- 3. Total safe lookup using pattern matching instead of partial `head` or `(!!)`
safeFirst :: [[a]] -> Maybe a
safeFirst ((x : _) : _) = Just x
safeFirst _             = Nothing

goodHaskellInit :: IO ()
goodHaskellInit = do
  let cfg = defaultServerConfig "localhost"
  let grid = initGrid rows cols defaultCell
  let cell = fromMaybe defaultCell (safeFirst [])

  -- Check array bounds explicitly before indexing
  let targetIdx = (1, 1)
  let ((minR, minC), (maxR, maxC)) = bounds grid
  let gridVal = if targetIdx >= (minR, minC) && targetIdx <= (maxR, maxC)
                then grid ! targetIdx
                else defaultCell

  print (cell, port cfg, gridVal)

```

**Haskell bad**

_Haskell's type system prevents null pointers, but GHC allows constructing records with omitted fields (emitting at most -Wmissing-fields, never an error) and allows partial list/array functions (head, !!, array) that crash with runtime exceptions when given empty or undersized collections._

```haskell
module BadHaskellInit where

import Data.Array (array, (!))

data ServerConfig = ServerConfig
  { host :: String
  , port :: Int
  , tags :: [String]
  } deriving (Show)

badHaskellInit :: IO ()
badHaskellInit = do
  -- BUG 1: Omitting 'port' and 'tags' compiles with only a warning (-Wmissing-fields).
  -- Evaluating 'port cfg' or 'tags cfg' throws a runtime exception!
  let cfg = ServerConfig { host = "localhost" }

  -- BUG 2: Partial list functions on empty collections compile with ZERO warnings
  let emptyMatrix = [] :: [[String]]
  let firstCell = head (head emptyMatrix) -- Runtime crash: Prelude.head: empty list

  -- BUG 3: Data.Array with missing index associations throws a runtime exception on access
  let grid = array ((0, 0), (1, 1)) [((0, 0), "A")] -- Indices (0,1), (1,0), (1,1) are uninitialized!
  print (firstCell, port cfg, grid ! (1, 1))

```
