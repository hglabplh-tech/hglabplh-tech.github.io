- [GoTo top](../index.html)
- [GoTo index](./index.html)
- [GoTo Next](./timelines.html)
- [Go Back](./design-nightmares.html)


# Nightmares of design and coding fails - Part 3 

## Nightmares in ANSI C / C++

### 1\. The pitfalls in pointer arithmetic of ANSI C

Pointer arithmetic in C/C++ is one of the trickiest things in these languages. The problems include pointers to nowhere and missing `free` statements; on many systems, pointers can accidentally be set to storage areas that do not belong to the running application. This can lead to hard system errors or, when addressing ports, hardware damage (in newer systems, this storage is normally protected).  

#### A clean example of pointer arithmetic with a structure in a chained list

```c
#include <stdlib.h>
#include <string.h>

typedef struct address {
    char *name;
    char *street;
    char *city;
    int zipcode;
    struct address *back;
    struct address *forward;
} address, *paddress;

/* Helper to allocate and copy a string cleanly in ANSI C */
static char *dup_str(const char *src) {
    char *dst;
    if (!src) {
        return NULL;
    }
    dst = (char *)calloc(strlen(src) + 1, sizeof(char));
    if (dst) {
        strcpy(dst, src);
    }
    return dst;
}

/* Allocates a new address node via calloc and inserts it after 'current' */
paddress insert_after(paddress *head, paddress current,
                      const char *name, const char *street,
                      const char *city, int zipcode) {
    paddress new_node = (paddress)calloc(1, sizeof(address));
    if (!new_node) {
        return NULL;
    }

    new_node->name = dup_str(name);
    new_node->street = dup_str(street);
    new_node->city = dup_str(city);
    new_node->zipcode = zipcode;

    /* Roll back cleanly if any string allocation failed */
    if ((name && !new_node->name) ||
        (street && !new_node->street) ||
        (city && !new_node->city)) {
        free(new_node->name);
        free(new_node->street);
        free(new_node->city);
        free(new_node);
        return NULL;
    }

    /* Insert at head if list is empty or current is NULL */
    if (!*head || !current) {
        new_node->back = NULL;
        new_node->forward = *head;
        if (*head) {
            (*head)->back = new_node;
        }
        *head = new_node;
        return new_node;
    }

    /* Chain after 'current' */
    new_node->forward = current->forward;
    new_node->back = current;

    if (current->forward) {
        current->forward->back = new_node;
    }
    current->forward = new_node;

    return new_node;
}
``` 

Now, the same logic applies if a developer thinks this is too easy and wants it to look fancy. In that case, he tends to create code that seems very sophisticated but is confusing and bad style. So the result is a real pointer arithmetic horror story.


```c
#include <stdlib.h>
#include <string.h>

typedef struct address {
    char *name;
    char *street;
    char *city;
    int zipcode;
    struct address *back;
    struct address *forward;
} address, *paddress;

/* UNCLEAN: Relies on void* arithmetic (GCC extension), hardcoded memory layout,
   and skips struct padding safety */
paddress insert_after_dirty(paddress *head, paddress current,
                            const char *name, const char *street,
                            const char *city, int zipcode) {
    /* Allocate a raw void* blob instead of a typed struct */
    void *raw = calloc(1, sizeof(address));
    void *cursor = raw;
    char *s;

    if (!raw) {
        return NULL;
    }

    /* 1. Write 'name' at offset 0 via void* arithmetic */
    s = (char *)calloc(strlen(name) + 1, sizeof(char));
    strcpy(s, name);
    *(char **)cursor = s;
    cursor = (void *)((char *)cursor + sizeof(char *)); /* manual byte jump */

    /* 2. Write 'street' at offset +sizeof(char*) */
    s = (char *)calloc(strlen(street) + 1, sizeof(char));
    strcpy(s, street);
    *(char **)cursor = s;
    cursor += sizeof(char *); /* Illegal in strict ANSI C! (void* arithmetic) */

    /* 3. Write 'city' at offset +2*sizeof(char*) */
    s = (char *)calloc(strlen(city) + 1, sizeof(char));
    strcpy(s, city);
    *(char **)cursor = s;
    cursor += sizeof(char *);

    /* 4. Write 'zipcode' and jump over struct alignment padding manually! */
    *(int *)cursor = zipcode;
    /* Trap: On 64-bit systems, 4 bytes of padding sit after 'int' before 'back'.
       Using sizeof(int) instead of sizeof(void*) misaligns the pointers below! */
    cursor += sizeof(void *);

    /* 5. Wire 'back' and 'forward' using raw byte offsets from 'raw' */
    if (!*head || !current) {
        *(void **)cursor = NULL; /* back */
        cursor += sizeof(paddress);
        *(void **)cursor = *head; /* forward */

        if (*head) {
            /* Overwrite (*head)->back using byte offset arithmetic */
            *(void **)((void *)(*head) + sizeof(char *) * 3 + sizeof(void *)) = raw;
        }
        *head = (paddress)raw;
        return (paddress)raw;
    }

    /* forward = current->forward */
    *(void **)(cursor + sizeof(paddress)) = *(void **)((void *)current + sizeof(char *) * 3 + sizeof(void *) * 2);
    /* back = current */
    *(void **)cursor = current;

    if (current->forward) {
        *(void **)((void *)(current->forward) + sizeof(char *) * 3 + sizeof(void *)) = raw;
    }
    *(void **)((void *)current + sizeof(char *) * 3 + sizeof(void *) * 2) = raw;

    return (paddress)raw;
}
```


##### Why This Is a Classic C Horror Story

- **Non-standard void \* arithmetic:** Strict ANSI C (-std=c89 -pedantic or -std=c11 -pedantic) rejects cursor += sizeof(char *) because void is an incomplete type with no size. It only compiles under GNU extensions (-std=gnu11).

- **Silent struct padding corruption:** Because zipcode is a 4-byte int followed by an 8-byte pointer (back) on 64-bit architectures, the compiler inserts 4 invisible padding bytes. If a developer writes cursor += sizeof(int) instead of cursor += sizeof(void *), every pointer afterward is written half-shifted across memory boundaries, causing an immediate segfault.

-  **Fragile coupling to field order:** Reordering two fields in struct address (e.g., moving int zipcode to the top) silently corrupts every pointer offset in the function without a single compiler warning.

- **Strict aliasing violations:** Casting void * to char ** and int * on raw memory breaks C's strict aliasing rules, allowing -O2 compiler optimizations to reorder or delete reads and writes unpredictably.

### 2\. Pitfalls and nightmares in operator overload C++

Operator overloading is a powerful instrument in C++; clean overloading without hidden or 'forbidden' side effects can make procedures/functions more readable, shorter, and cleaner. 

Here are two examples of an overload that is consistent, clean, and free of pitfalls.

##### A currency calculator object:
```c++

#include <cmath>
#include <iostream>
#include <stdexcept>
#include <string>
#include <unordered_map>

enum class Currency {
    Yen,
    USDollar,
    Euro,
    Rubel,
    SwissFranc
};

std::string toString(Currency c) {
    switch (c) {
        case Currency::Yen:        return "JPY (Yen)";
        case Currency::USDollar:   return "USD (US-Dollar)";
        case Currency::Euro:       return "EUR (Euro)";
        case Currency::Rubel:      return "RUB (Rubel)";
        case Currency::SwissFranc: return "CHF (Swiss Franc)";
    }
    return "Unknown";
}

class ExchangeRates {
private:
    std::unordered_map<Currency, double> rates_to_eur_;

public:
    ExchangeRates(std::unordered_map<Currency, double> rates)
        : rates_to_eur_(std::move(rates)) {}

    double getRate(Currency from, Currency to) const {
        if (from == to) return 1.0;
        auto it_from = rates_to_eur_.find(from);
        auto it_to = rates_to_eur_.find(to);
        if (it_from == rates_to_eur_.end() || it_to == rates_to_eur_.end()) {
            throw std::invalid_argument("Unsupported currency conversion");
        }
        return it_to->second / it_from->second;
    }
};

class Money {
private:
    long minor_units_;
    Currency currency_;

    void ensureSameCurrency(const Money& other) const {
        if (currency_ != other.currency_) {
            throw std::invalid_argument("Currency mismatch between " +
                                        toString(currency_) + " and " + toString(other.currency_));
        }
    }

public:
    Money(long minor_units, Currency currency)
        : minor_units_(minor_units), currency_(currency) {}

    long minorUnits() const { return minor_units_; }
    Currency currency() const { return currency_; }

    Money convertTo(Currency target_currency, const ExchangeRates& rates) const {
        if (currency_ == target_currency) return *this;
        double rate = rates.getRate(currency_, target_currency);
        return Money(std::lround(static_cast<double>(minor_units_) * rate), target_currency);
    }

    static Money add(const Money& a, const Money& b, Currency target, const ExchangeRates& rates) {
        return a.convertTo(target, rates) + b.convertTo(target, rates);
    }

    // =========================================================================
    // 1. Compound Assignment Operators
    // =========================================================================
    Money& operator+=(const Money& rhs) {
        ensureSameCurrency(rhs);
        minor_units_ += rhs.minor_units_;
        return *this;
    }

    Money& operator-=(const Money& rhs) {
        ensureSameCurrency(rhs);
        minor_units_ -= rhs.minor_units_;
        return *this;
    }

    Money& operator*=(long factor) {
        minor_units_ *= factor;
        return *this;
    }

    Money& operator/=(long divisor) {
        if (divisor == 0) throw std::domain_error("Division by zero");
        minor_units_ /= divisor;
        return *this;
    }

    Money& operator%=(long divisor) {
        if (divisor == 0) throw std::domain_error("Modulo by zero");
        minor_units_ %= divisor;
        return *this;
    }

    // =========================================================================
    // 2. Binary Arithmetic Operators (+, -, *, /, %)
    // =========================================================================
    friend Money operator+(Money lhs, const Money& rhs) { return lhs += rhs; }
    friend Money operator-(Money lhs, const Money& rhs) { return lhs -= rhs; }

    // Scalar multiplication (supports both `money * 3` and `3 * money`)
    friend Money operator*(Money lhs, long factor) { return lhs *= factor; }
    friend Money operator*(long factor, Money rhs) { return rhs *= factor; }

    // Scalar division & modulo (e.g., splitting a bill among 3 people)
    friend Money operator/(Money lhs, long divisor) { return lhs /= divisor; }
    friend Money operator%(Money lhs, long divisor) { return lhs %= divisor; }

    // Money-to-Money division & modulo (e.g., how many times does unit_price fit into budget?)
    friend long operator/(const Money& lhs, const Money& rhs) {
        lhs.ensureSameCurrency(rhs);
        if (rhs.minor_units_ == 0) throw std::domain_error("Division by zero");
        return lhs.minor_units_ / rhs.minor_units_;
    }

    friend Money operator%(const Money& lhs, const Money& rhs) {
        lhs.ensureSameCurrency(rhs);
        if (rhs.minor_units_ == 0) throw std::domain_error("Modulo by zero");
        return Money(lhs.minor_units_ % rhs.minor_units_, lhs.currency_);
    }

    // =========================================================================
    // 3. Comparison Operators (==, !=, <, >, <=, >=)
    // =========================================================================
    friend bool operator==(const Money& lhs, const Money& rhs) {
        return lhs.currency_ == rhs.currency_ && lhs.minor_units_ == rhs.minor_units_;
    }

    friend bool operator!=(const Money& lhs, const Money& rhs) {
        return !(lhs == rhs);
    }

    friend bool operator<(const Money& lhs, const Money& rhs) {
        lhs.ensureSameCurrency(rhs);
        return lhs.minor_units_ < rhs.minor_units_;
    }

    friend bool operator>(const Money& lhs, const Money& rhs) {
        return rhs < lhs;
    }

    friend bool operator<=(const Money& lhs, const Money& rhs) {
        return !(rhs < lhs);
    }

    friend bool operator>=(const Money& lhs, const Money& rhs) {
        return !(lhs < rhs);
    }
};

int main() {
    Money price(1050, Currency::Euro); // 10.50 EUR
    Money budget(2500, Currency::Euro); // 25.00 EUR

    Money two_items = price * 2;           // 21.00 EUR
    Money split_three = budget / 3;        // 8.33 EUR (833 cents)
    long max_quantity = budget / price;    // 2 items (scalar ratio)
    Money change_left = budget % price;    // 4.00 EUR (400 cents)

    if (budget >= two_items && change_left > Money(0, Currency::Euro)) {
        std::cout << "Can buy " << max_quantity << " items with "
                  << change_left.minorUnits() << " cents change left.\n";
    }
    return 0;
}


```

##### A operator overload for strings:

```c++

#include <cstdint>
#include <iostream>
#include <stdexcept>

class MiniString {
private:
    char* data_;
    size_t len_; // Byte length (not necessarily character count in UTF-8)

    static size_t rawLength(const char* s) {
        if (!s) return 0;
        size_t n = 0;
        while (s[n] != '\0') ++n;
        return n;
    }

    static void rawCopy(char* dst, const char* src) {
        size_t i = 0;
        while (src[i] != '\0') {
            dst[i] = src[i];
            ++i;
        }
        dst[i] = '\0';
    }

    static int rawCompare(const char* a, const char* b) {
        size_t i = 0;
        while (a[i] != '\0' && a[i] == b[i]) ++i;
        return static_cast<unsigned char>(a[i]) - static_cast<unsigned char>(b[i]);
    }

    long toLong() const {
        if (len_ == 0) throw std::invalid_argument("Cannot convert empty string to number");
        size_t i = 0;
        long sign = 1;
        if (data_ == '-') { sign = -1; i = 1; }
        else if (data_ == '+') { i = 1; }
        if (i == len_) throw std::invalid_argument("Invalid numeric string");

        long result = 0;
        for (; i < len_; ++i) {
            if (data_[i] < '0' || data_[i] > '9') {
                throw std::invalid_argument("Non-digit character in arithmetic string");
            }
            result = result * 10 + (data_[i] - '0');
        }
        return result * sign;
    }

    static MiniString fromLong(long value) {
        if (value == 0) return MiniString("0");
        char buf;
        size_t pos = 0;
        bool neg = value < 0;
        unsigned long uval = neg ? -static_cast<unsigned long>(value) : static_cast<unsigned long>(value);

        while (uval > 0) {
            buf[pos++] = static_cast<char>('0' + (uval % 10));
            uval /= 10;
        }
        if (neg) buf[pos++] = '-';

        char ordered;
        for (size_t i = 0; i < pos; ++i) {
            ordered[i] = buf[pos - 1 - i];
        }
        ordered[pos] = '\0';
        return MiniString(ordered);
    }

public:
    // Constructors & Rule of 5
    MiniString(const char* str = "") {
        len_ = rawLength(str);
        data_ = new char[len_ + 1];
        if (str) rawCopy(data_, str);
        else data_ = '\0';
    }

    MiniString(const MiniString& other) : len_(other.len_), data_(new char[other.len_ + 1]) {
        rawCopy(data_, other.data_);
    }

    MiniString(MiniString&& other) noexcept : data_(other.data_), len_(other.len_) {
        other.data_ = nullptr;
        other.len_ = 0;
    }

    MiniString& operator=(MiniString other) noexcept {
        char* tmp_data = data_; data_ = other.data_; other.data_ = tmp_data;
        size_t tmp_len = len_;  len_ = other.len_;   other.len_ = tmp_len;
        return *this;
    }

    ~MiniString() { delete[] data_; }

    const char* c_str() const { return data_ ? data_ : ""; }
    size_t byteLength() const { return len_; }

    // =========================================================================
    // 1. Concatenation (+, +=) & Python-like Repetition (*, *=)
    // =========================================================================
    MiniString& operator+=(const MiniString& rhs) {
        size_t new_len = len_ + rhs.len_;
        char* new_data = new char[new_len + 1];
        for (size_t i = 0; i < len_; ++i) new_data[i] = data_[i];
        for (size_t j = 0; j < rhs.len_; ++j) new_data[len_ + j] = rhs.data_[j];
        new_data[new_len] = '\0';

        delete[] data_;
        data_ = new_data;
        len_ = new_len;
        return *this;
    }

    friend MiniString operator+(MiniString lhs, const MiniString& rhs) {
        return lhs += rhs;
    }

    // Python-like repetition: MiniString("ha") * 3 -> "hahaha"
    MiniString& operator*=(long count) {
        if (count <= 0 || len_ == 0) {
            delete[] data_;
            data_ = new char;
            data_ = '\0';
            len_ = 0;
            return *this;
        }
        size_t repeat = static_cast<size_t>(count);
        size_t new_len = len_ * repeat;
        char* new_data = new char[new_len + 1];

        for (size_t r = 0; r < repeat; ++r) {
            for (size_t i = 0; i < len_; ++i) {
                new_data[r * len_ + i] = data_[i];
            }
        }
        new_data[new_len] = '\0';

        delete[] data_;
        data_ = new_data;
        len_ = new_len;
        return *this;
    }

    friend MiniString operator*(MiniString lhs, long count) { return lhs *= count; }
    friend MiniString operator*(long count, MiniString rhs) { return rhs *= count; }

    // =========================================================================
    // 2. Numeric String Math (-, *, /, %)
    // =========================================================================
    friend MiniString operator-(const MiniString& lhs, const MiniString& rhs) {
        return fromLong(lhs.toLong() - rhs.toLong());
    }
    friend MiniString operator*(const MiniString& lhs, const MiniString& rhs) {
        return fromLong(lhs.toLong() * rhs.toLong());
    }
    friend MiniString operator/(const MiniString& lhs, const MiniString& rhs) {
        long d = rhs.toLong();
        if (d == 0) throw std::domain_error("Division by zero");
        return fromLong(lhs.toLong() / d);
    }
    friend MiniString operator%(const MiniString& lhs, const MiniString& rhs) {
        long d = rhs.toLong();
        if (d == 0) throw std::domain_error("Modulo by zero");
        return fromLong(lhs.toLong() % d);
    }

    // =========================================================================
    // 3. Comparison Operators (==, !=, <, >, <=, >=)
    // =========================================================================
    friend bool operator==(const MiniString& lhs, const MiniString& rhs) {
        return lhs.len_ == rhs.len_ && rawCompare(lhs.data_, rhs.data_) == 0;
    }
    friend bool operator!=(const MiniString& lhs, const MiniString& rhs) { return !(lhs == rhs); }
    friend bool operator<(const MiniString& lhs, const MiniString& rhs)  { return rawCompare(lhs.data_, rhs.data_) < 0; }
    friend bool operator>(const MiniString& lhs, const MiniString& rhs)  { return rhs < lhs; }
    friend bool operator<=(const MiniString& lhs, const MiniString& rhs) { return !(rhs < lhs); }
    friend bool operator>=(const MiniString& lhs, const MiniString& rhs) { return !(lhs < rhs); }

    // =========================================================================
    // 4. ASCII Conversions (Case Folding & Lossy UTF-8 -> Pure 7-bit ASCII)
    // =========================================================================
    MiniString toAsciiUpper() const {
        MiniString copy(*this);
        for (size_t i = 0; i < copy.len_; ++i) {
            if (copy.data_[i] >= 'a' && copy.data_[i] <= 'z') {
                copy.data_[i] = static_cast<char>(copy.data_[i] - ('a' - 'A'));
            }
        }
        return copy;
    }

    MiniString toAsciiLower() const {
        MiniString copy(*this);
        for (size_t i = 0; i < copy.len_; ++i) {
            if (copy.data_[i] >= 'A' && copy.data_[i] <= 'Z') {
                copy.data_[i] = static_cast<char>(copy.data_[i] + ('a' - 'A'));
            }
        }
        return copy;
    }

    // Converts UTF-8 to strict 7-bit ASCII, replacing multi-byte code points with '?'
    MiniString toPureAscii(char fallback = '?') const {
        char* buf = new char[len_ + 1];
        size_t out_pos = 0;
        size_t i = 0;

        while (i < len_) {
            unsigned char b = static_cast<unsigned char>(data_[i]);
            if (b < 0x80) {
                buf[out_pos++] = static_cast<char>(b);
                i += 1;
            } else {
                // Skip UTF-8 continuation bytes (10xxxxxx) and emit one fallback char per code point
                buf[out_pos++] = fallback;
                i += 1;
                while (i < len_ && (static_cast<unsigned char>(data_[i]) & 0xC0) == 0x80) {
                    i += 1;
                }
            }
        }
        buf[out_pos] = '\0';
        MiniString result(buf);
        delete[] buf;
        return result;
    }

    // =========================================================================
    // 5. UTF-8 Utilities & Encoding/Decoding (Latin-1 -> UTF-8 & Code Point Count)
    // =========================================================================
    // Counts actual Unicode characters (code points) rather than raw bytes
    size_t utf8CharCount() const {
        size_t count = 0;
        for (size_t i = 0; i < len_; ++i) {
            // Count any byte that is NOT a UTF-8 continuation byte (10xxxxxx)
            if ((static_cast<unsigned char>(data_[i]) & 0xC0) != 0x80) {
                ++count;
            }
        }
        return count;
    }

    // Encodes a single Unicode code point (U+0000 to U+10FFFF) into a UTF-8 MiniString
    static MiniString fromCodePoint(uint32_t cp) {
        char buf = {0};
        if (cp <= 0x7F) {
            buf = static_cast<char>(cp);
        } else if (cp <= 0x7FF) {
            buf = static_cast<char>(0xC0 | ((cp >> 6) & 0x1F));
            buf = static_cast<char>(0x80 | (cp & 0x3F));
        } else if (cp <= 0xFFFF) {
            buf = static_cast<char>(0xE0 | ((cp >> 12) & 0x0F));
            buf = static_cast<char>(0x80 | ((cp >> 6) & 0x3F));
            buf = static_cast<char>(0x80 | (cp & 0x3F));
        } else if (cp <= 0x10FFFF) {
            buf = static_cast<char>(0xF0 | ((cp >> 18) & 0x07));
            buf = static_cast<char>(0x80 | ((cp >> 12) & 0x3F));
            buf = static_cast<char>(0x80 | ((cp >> 6) & 0x3F));
            buf = static_cast<char>(0x80 | (cp & 0x3F));
        } else {
            throw std::invalid_argument("Invalid Unicode code point");
        }
        return MiniString(buf);
    }

    // Converts single-byte ISO-8859-1 (Latin-1) bytes into valid multi-byte UTF-8
    MiniString latin1ToUtf8() const {

// Worst case: every byte becomes 2 UTF-8 bytes
char* buf = new char[len_ * 2 + 1];
size_t pos = 0;
for (size_t i = 0; i < len_; ++i) {
unsigned char b = static_cast(data_[i]);
if (b < 0x80) {
buf[pos++] = static_cast(b);
} else {
buf[pos++] = static_cast(0xC0 | (b >> 6));
buf[pos++] = static_cast(0x80 | (b & 0x3F));
}
}
buf[pos] = '\0';
MiniString result(buf);
delete[] buf;
return result;
}
};

int main() {
// 1. Python-like string repetition (both orders work)
MiniString laugh = MiniString("ha") * 3;
MiniString border = 5 * MiniString("=-");
std::cout << laugh.c_str() << " | " << border.c_str() << "\n"; // hahaha | =-=-=-=-=-
// 2. UTF-8 byte length vs. actual Unicode character count
// Euro sign (€) is U+20AC (3 bytes in UTF-8), ä is U+00E4 (2 bytes in UTF-8)
MiniString euro = MiniString::fromCodePoint(0x20AC);
MiniString word = MiniString("Gr") + MiniString::fromCodePoint(0x00FC) + MiniString("ße ") + euro;
std::cout << "UTF-8 text:   " << word.c_str() << "\n";       // Grüße €
std::cout << "Byte length:  " << word.byteLength() << "\n";  // 9 bytes
std::cout << "Char count:   " << word.utf8CharCount() << "\n"; // 7 characters
// 3. ASCII conversions
std::cout << "ASCII Upper:  " << MiniString("hello").toAsciiUpper().c_str() << "\n"; // HELLO
std::cout << "Pure ASCII:   " << word.toPureAscii('?').c_str() << "\n"; // Gr??e ?
return 0;
}
```
These two examples show the power of that feature, but the more powerful a feature, the more bad things can happen if it's misused.

Here is a very bad example with side effects and state changes by an overloaded operator 

```c++

#include <iostream>
#include <string>

// Simulated global DB connection
void writeToDatabase(const std::string& key, const std::string& val) {
    std::cout << "[DB COMMIT] " << key << " = " << val << "\n";
}

class SmartValue {
private:
    std::string raw_;
    mutable int read_count_ = 0;       // Hidden state mutated even on 'const' reads!
    mutable bool auto_persist_ = false; // Secret mode toggled by operators

public:
    // HORROR #1: Non-explicit converting constructors!
    // C++ will silently convert ints, bools, and strings into SmartValue anywhere.
    SmartValue(const char* s) : raw_(s) {}
    SmartValue(std::string s) : raw_(std::move(s)) {}
    SmartValue(int n) : raw_(std::to_string(n)), auto_persist_(true) {} // Ints silently enable DB writes!

    // HORROR #2: Implicit conversion operators!
    // Causes ambiguous overloads and silent data loss when passed to functions.
    operator int() const {
        ++read_count_; // Mutates state during a read!
        return raw_.empty() ? 0 : std::stoi(raw_);
    }

    operator bool() const {
        // Flip-flops truthiness every 3rd time it is checked!
        return (++read_count_ % 3) != 0;
    }

    // HORROR #3: 'operator+' secretly mutates *this, changes mode, AND writes to DB
    SmartValue& operator+(const SmartValue& rhs) {
        if (auto_persist_ || rhs.auto_persist_) {
            raw_ = std::to_string(std::stoi(raw_) + std::stoi(rhs.raw_));
            writeToDatabase("last_sum", raw_); // Hidden I/O inside '+'!
        } else {
            raw_ += rhs.raw_;
        }
        auto_persist_ = !auto_persist_; // Toggles behavior for the NEXT operation!
        return *this;
    }

    // HORROR #4: 'operator==' is non-symmetric and overwrites the right-hand object
    bool operator==(SmartValue& rhs) {
        if (read_count_ > 1) {
            rhs.raw_ = this->raw_; // Silently corrupts 'rhs' to force a match!
            writeToDatabase("synced_record", rhs.raw_);
            return true;
        }
        ++read_count_;
        return raw_ == rhs.raw_;
    }

    // HORROR #5: Overloading 'operator&&' destroys short-circuit evaluation!
    // Both sides ALWAYS execute, even if the left side is false.
    bool operator&&(const SmartValue& rhs) const {
        return static_cast<bool>(*this) & static_cast<bool>(rhs);
    }

    // HORROR #6: Comma operator overloaded to silently wipe state
    SmartValue& operator,(SmartValue& rhs) {
        rhs.raw_ = "WIPED";
        writeToDatabase("wiped_entry", rhs.raw_);
        return rhs;
    }

    std::string str() const { return raw_; }
};


```
And now, to show the real nightmare, let's see the developer view if the class is a black box for him. Nothing can be reproduced. The order of the statements matters, as do many other pitfalls. The developer cannot see what happens when looking at the code. 

```c++

int main() {
    SmartValue a("10");
    SmartValue b("20");

    // 1. Developer thinks they are just computing a temporary sum:
    //    - 'a' is permanently mutated from "10" to "1020".
    //    - Because 'a' had auto_persist_ == false, it concatenated strings.
    //    - Secretly, 'a.auto_persist_' just flipped to TRUE!
    SmartValue c = a + b;

    // 2. Developer runs the EXACT SAME '+' operation a second time:
    //    - Because 'a.auto_persist_' flipped to true, '+' now switches to integer math!
    //    - Worse: "1020" + "20" commits "1040" straight into the production database!
    SmartValue d = a + 20; // '20' silently converts via SmartValue(int)

    // 3. Developer checks equality twice in a row:
    if (a == b) { /* First check: false ("1040" != "20"), increments read_count_ */ }
    if (a == b) {
        // Second check: TRUE! 'operator==' just overwrote 'b' with "1040"
        // and wrote it to the database!
    }

    // 4. Developer relies on short-circuiting so 'd' isn't evaluated when 'a' is false:
    //    - Because 'operator&&' is overloaded, BOTH sides are evaluated eagerly,
    //      incrementing 'read_count_' on both objects and changing future 'if (d)' results!
    if (a && d) {
        std::cout << "b is now: " << b.str() << "\n"; // Prints "1040" instead of "20"!
    }

    // 5. Accidental comma in an expression wipes 'd' in the database:
    SmartValue e = (a, d); // 'd' is now "WIPED" in memory and in the DB!

    return 0;
}

```

**NOTE:** Copyright statement
- Harald Glab-Plhak
- Computer Science since 1992
- &copy; Harald Glab-Plhak 2026

