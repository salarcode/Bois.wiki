# Bois Binary Format

BOIS stands for **B**inary **O**bject **I**ndexed **S**erializer.

The format has no header, no type names and no member names. The data is only the values, written one after another in a fixed order. The reader must use the same class (the schema) as the writer to know what comes next.

Many values start with an *index byte*. The index byte says whether the value is null, and it can hold a small number by itself. That is why the format is called *indexed*.

All multi-byte numbers are little-endian.

---

# The Index Byte

The index byte has two flags:

| Bits | Hex | Meaning |
|---|---|---|
| `1000 0000` | `0x80` | **Embedded.** The value is in the low bits of this byte. Nothing follows. |
| `0100 0000` | `0x40` | **Null.** The whole byte must be exactly `0x40`. Nothing follows. |
| `0000 0000` | `0x00` | **Not embedded.** The value follows in the next bytes. |

How big a number can be embedded depends on the type:

* **Nullable types:** 0 to 63 (the low 6 bits, mask `0x3F`). Bit 6 is kept free, so the embedded byte never looks like the null byte `0x40`.
* **Non-nullable `float`, `double` and `decimal`:** 0 to 127 (the low 7 bits, mask `0x7F`).

Negative numbers are never embedded. There is no negative flag.

### Example: embedding
Writing `int? x = 50`:
* 50 is in the range 0..63, so it is embedded.
* `50 = 0011 0010`, plus the embedded flag `1000 0000`.
* Result: `1011 0010` = `0xB2`. One byte.

Writing `int? x = 1000`:
* 1000 is bigger than 63, so it is not embedded.
* Result: `0x00` (not embedded), then 1000 as a var-int: `0x00 0xD0 0x0F`.

Reading works the same way backwards: the reader knows the type from the class, reads the index byte, checks the flags, and then reads what follows if anything.

---

# Var-ints

Most integers are stored as *var-ints* (also called LEB128). A var-int uses as few bytes as the number needs:

* Each byte holds 7 bits of the number, lowest bits first.
* The top bit (`0x80`) of a byte is set when more bytes follow.
* 0..127 takes 1 byte, 128..16383 takes 2 bytes, and so on.
* The largest sizes are 3 bytes for 16-bit numbers, 5 bytes for 32-bit numbers and 10 bytes for 64-bit numbers.

**Signed numbers** are first changed with *zigzag* encoding, so small negative numbers stay small:

| Number | Zigzag value |
|---|---|
| 0 | 0 |
| -1 | 1 |
| 1 | 2 |
| -2 | 3 |
| 2 | 4 |

The zigzag value is `(n << 1) ^ (n >> 31)` for 32-bit numbers (`>> 63` for 64-bit, `>> 15` for 16-bit).

**Unsigned numbers** are written as var-ints directly, with no zigzag.

## Counts
Every count and length (collection count, member count, string length) uses the same format. In this document it is called **count**:

| Value | Bytes |
|---|---|
| 0..63 | one byte: `0x80 | n` |
| 64 or more | `0x00`, then n as an unsigned var-int |
| null (null collection or string) | `0x40` |

Examples: count 3 → `0x83`. Count 64 → `0x00 0x40` (here `0x40` is the var-int for 64, not null, because it comes after `0x00`). Count 200 → `0x00 0xC8 0x01`.

---

# Simple Data Types

### byte, sbyte
One raw byte. No index byte.
* `byte 200` → `0xC8`
* `sbyte -1` → `0xFF`

### byte?, sbyte?
* Null → `0x40`
* 0..63 → embedded: `0x80 | value`
* Anything else, including negative `sbyte` values → `0x00`, then one raw byte

Examples: `byte? 5` → `0x85`. `byte? 200` → `0x00 0xC8`. `sbyte? -1` → `0x00 0xFF`.

### short, int, long
A zigzag var-int. No index byte.
* `int 0` → `0x00`
* `int 50` → `0x64`
* `int 1000` → `0xD0 0x0F`
* `int -1` → `0x01`
* `int -1000` → `0xCF 0x0F`

### ushort, uint, ulong
An unsigned var-int. No index byte.
* `uint 50` → `0x32`
* `uint 1000` → `0xE8 0x07`

### short?, int?, long?
* Null → `0x40`
* 0..63 → embedded: `0x80 | value`
* Anything else, including all negative numbers → `0x00`, then a zigzag var-int

Examples: `int? 50` → `0xB2`. `int? 64` → `0x00 0x80 0x01`. `int? -1` → `0x00 0x01`.

### ushort?, uint?, ulong?
* Null → `0x40`
* 0..63 → embedded: `0x80 | value`
* Anything else → `0x00`, then an unsigned var-int

Example: `uint? 1000` → `0x00 0xE8 0x07`.

### bool
One raw byte: `0x00` for false, `0x01` for true. When reading, any byte other than `0x00` is true.

### bool?
* Null → `0x40`
* False → `0x80`
* True → `0x81`

### char
Two raw bytes: the UTF-16 code unit, little-endian. No index byte.
* `'A'` → `0x41 0x00`

### char?
Stored like `ushort?`:
* `'0'` (48) → `0xB0`
* `'A'` (65) → `0x00 0x41`
* `'é'` (233) → `0x00 0xE9 0x01`
* Null → `0x40`

---

# Floating-Point Numbers

### float, double
The value is taken as its IEEE 754 bits (4 bytes for `float`, 8 for `double`), little-endian. Low-order bytes that are zero are dropped, and only the top bytes are kept. Many common values, such as whole numbers, end in zero bytes, so they get shorter.

* **Zero** (`+0.0`) → `0x80`
* **One byte left**, and it is 127 or less → embedded: `0x80 | byte`
* **Otherwise** → `[n][n bytes]`. Here the index byte holds the number of bytes, 1 to 8. The bytes are the top bytes of the value, little-endian.

The reader puts the bytes back at the top of the value and fills the rest with zeros.

Examples:
* `double 2.0` → `0xC0` (its bits are `0x4000000000000000`, so only the byte `0x40` is left, and it is embedded)
* `double 1.0` → `0x02 0xF0 0x3F`
* `double 1.5` → `0x02 0xF8 0x3F`
* `double 0.1` → `0x08 0x9A 0x99 0x99 0x99 0x99 0x99 0xB9 0x3F`
* `double -2.0` → `0x01 0xC0` (the byte `0xC0` is bigger than 127, so it is not embedded)
* `float 1.0f` → `0x02 0x80 0x3F`

NaN, infinity and `-0.0` have no special handling. They are stored by their bits like any other value.

### float?, double?
The same, except:
* Null → `0x40`
* Only a byte of 63 or less is embedded

Example: `double? 2.0` → `0x01 0x40`, because `0x40` is bigger than 63.

### decimal
The value is taken as 16 bytes, from `decimal.GetBits`: `lo`, `mid`, `hi`, `flags`, each a 4-byte little-endian integer. High-order bytes that are zero are dropped, and only the low bytes are kept.

* **Zero** → `0x80`
* **One byte left**, and it is 127 or less → embedded: `0x80 | byte`
* **Otherwise** → `[n][n bytes]`. Here the index byte holds the number of bytes, 1 to 16.

The reader fills the missing high bytes with zeros.

The scale is in byte 14 and the sign is in byte 15. So a decimal with digits after the point, or a negative decimal, takes 15 or 16 bytes.

Examples:
* `decimal 50` → `0xB2`
* `decimal 1000` → `0x02 0xE8 0x03`
* `decimal 1.5` → `0x0F 0x0F`, then 13 zero bytes, then `0x01` (the scale)
* `decimal -1` → `0x10 0x01`, then 14 zero bytes, then `0x80` (the sign)

### decimal?
The same as `decimal`, except null is `0x40` and only a byte of 63 or less is embedded.
* `decimal? 100` → `0x01 0x64`

---

# Strings and Byte Arrays

### string
* Null → `0x40`
* Empty → `0x80`
* Otherwise → `[count][bytes]`. The count is the number of bytes, not characters.

The encoding is UTF-8 by default. It can be changed with `BoisSerializer.Encoding` or `BoisCodeGen.DefaultEncoding`. The writer and the reader must use the same encoding.

Examples:
* `"abc"` → `0x83 0x61 0x62 0x63`
* A 200-byte string → `0x00 0xC8 0x01`, then the 200 bytes

### byte[]
The same as a string: null → `0x40`, empty → `0x80`, otherwise `[count][bytes]`.
* `[1, 2, 3]` → `0x83 0x01 0x02 0x03`

### char[]
Nothing special. It is stored like any array: `[count]`, then 2 bytes per character.

---

# Other Built-in Types

### DateTime
`[kind: raw byte][ticks: zigzag var-int]`
* The kind is 0 for Unspecified, 1 for Utc and 2 for Local.
* The ticks are stored exactly as the value holds them. There is no conversion to UTC.
* `DateTime.MinValue` is stored as ticks 0, and `DateTime.MaxValue` as ticks 1, to keep them short.

Examples: `MinValue` → `0x00 0x00`. `MaxValue` → `0x00 0x02`.

### DateTime?
`[kind: byte? format][ticks: zigzag var-int]`
* Null → `0x40`, and nothing follows.
* Otherwise the kind is embedded: Unspecified → `0x80`, Utc → `0x81`, Local → `0x82`.

### DateTimeOffset
`[offset in minutes: zigzag var-int][ticks: zigzag var-int]`

The ticks are the local clock time (`DateTimeOffset.Ticks`). For example, an offset of +03:30 (210 minutes) → `0xA4 0x03`, then the ticks.

### DateTimeOffset?
`[offset in minutes: short? format][ticks: zigzag var-int]`. Null is `0x40` in place of the offset, and nothing follows.

### TimeSpan
The ticks as a zigzag var-int.
* `TimeSpan.Zero` → `0x00`
* One second → `0x80 0xDA 0xC4 0x09`

### TimeSpan?
The ticks in the `long?` format.
* `TimeSpan.Zero` → `0x80`
* One second → `0x00 0x80 0xDA 0xC4 0x09`

### DateOnly, DateOnly? (.NET 6 or later)
`DayNumber` in the `int` or `int?` format. `MinValue` is stored as 0, and `MaxValue` as 1.
* 2024-01-01 → `0x8A 0x99 0x5A`

### TimeOnly, TimeOnly? (.NET 6 or later)
The ticks in the `long` or `long?` format. `MinValue` is stored as 0, and `MaxValue` as 1.

### Guid
* `Guid.Empty` → `0x00`
* Otherwise → `0x10`, then the 16 bytes from `Guid.ToByteArray()`

### Guid?
* Null → `0x40`
* `Guid.Empty` → `0x80`
* Otherwise → `0x90`, then the 16 bytes from `Guid.ToByteArray()`

### Enums
An enum is stored exactly like its underlying type. For example, an `int` enum is a zigzag var-int, and a `byte` enum is one raw byte. A nullable enum uses the nullable format of its underlying type.

### Uri
A string, holding `Uri.ToString()`. It is always UTF-8, whatever encoding is set. It is read back as a relative or absolute Uri.

### Version
A string, holding `Version.ToString()`. It is always ASCII, whatever encoding is set.
* `1.2.3.4` → `0x87 0x31 0x2E 0x32 0x2E 0x33 0x2E 0x34`

### Color, Color?
`Color.ToArgb()` in the `int` or `int?` format.

### DBNull
* A value → `0x01`
* Null → `0x40`

### DataSet, DataTable
Supported by `BoisSerializer` only, not by the source generator.

* **DataSet:** null → `0x40`. Otherwise `[table count][DataSetName: string]`, then each table.
* **DataTable:** null → `0x40`. Otherwise:
  1. `[column count][TableName: string]`
  2. For each column: `[Caption: string][ColumnName: string][type name: string]`. In the type name, `System.` is replaced by `0.`.
  3. `[row count: zigzag var-int]`
  4. Each cell, row by row, in the format of its column type.

---

# Objects

### The root value
There is no header. The data starts with the root value itself.

* With `BoisSerializer`, a null root can't be written. It throws `ArgumentNullException`.
* With the source generator, a null root is written as `0x40`.

### Classes
* Null → `0x40`
* Otherwise → `[member count][member][member]...`

The member count is the number of members the class writes. The reader checks it for null, but doesn't use the number.

A class with no members writes nothing at all, not even a null byte. So a null value of such a class is not kept.

Example: a class with three `int` members set to 1, 2 and 3 → `0x83 0x02 0x04 0x06`.

### Structs
A struct is never null, so it has no index byte and no member count. Its members are written one after another.

Example: a struct with two `int` members, 42 and 43 → `0x54 0x56`.

### Which members are written
* Public fields, including `readonly` fields.
* Public properties that have a setter of any kind: public, private, internal or `init`.

These are not written:
* Properties without a setter.
* Static members.
* Private and internal fields.
* A base class property whose setter is private.
* Members marked with `[BoisMember(false)]`.
* All fields, or all properties, when the class has `[BoisContract(false, ...)]` or `[BoisContract(..., false)]`.

### Member order
1. All fields first, then all properties.
2. Within each group, the class's own members come first, then the members of its base class, then the base class's base, and so on. Each class's members are in the order they are declared.
3. On a class that is not versioned, `[BoisMember(n)]` changes the order. Members are listed one by one, and each marked member is put at position `n` (counting from 0). If fewer than `n` members have been listed so far, it goes at the end.

Changing the order changes the data. Old data then goes into the wrong members.

### Members that hold objects
A member is written by its type:

| Member type | Bytes |
|---|---|
| A built-in type (number, string, DateTime, ...) | Its own format, as described above |
| A class | Null → `0x40`. Otherwise `0x00`, then the class's own bytes (`[member count][members]`). |
| A struct | The struct's members, with no prefix |
| A nullable struct (`Point?`) | Null → `0x40`. Otherwise `0x00`, then the struct's members. |
| A collection or dictionary | Its own format, as described below |

### Inheritance
The runtime type of a value is never written. A member is always written as its declared type.

* A subclass in a member of the base type is written with the base type's members only. It is read back as the base type.
* An `object` member has no members, so its content is lost.
* An abstract class or an interface type can't be read back, because the reader has to create an instance.

---

# Collections

### Lists, arrays and sets
* Null → `0x40`
* Otherwise → `[count][item][item]...`, in the collection's own order

Items have no `0x00` prefix, unlike members:

| Item type | Bytes |
|---|---|
| A built-in type | Its own format. A nullable type has its own null byte `0x40`. |
| A class | Null → `0x40`. Otherwise the class's own bytes (`[member count][members]`). |
| A struct | The struct's members |
| A nullable struct (`Point?`) | See "Nullable struct items" below |

Examples:
* `int[] { 1, 2, 3 }` → `0x83 0x02 0x04 0x06`
* `List<string> { "a", null, "b" }` → `0x83 0x81 0x61 0x40 0x81 0x62`

### NameValueCollection
* Null → `0x40`
* Otherwise → `[count]`, then for each key: `[key: string][value: string]`

A key with more than one value is written as one string, with the values joined by commas.

### Dictionaries
* Null → `0x40`
* Otherwise → `[count][key][value][key][value]...`, in the dictionary's own order

Keys and values follow the same rules as collection items.

Example: `Dictionary<string, int> { ["one"] = 1, ["two"] = 2 }` → `0x82 0x83 0x6F 0x6E 0x65 0x02 0x83 0x74 0x77 0x6F 0x04`

### Nullable struct items
This covers collections of nullable structs such as `List<Point?>`. It doesn't cover built-in types such as `int?`, which have their own null byte. The count byte says whether item markers follow:

* **At least one item has a value:** the count is `0xC0 | n` (n ≤ 63), or `0x01` then n as an unsigned var-int. Then each item is `0x40` for null, or `0x00` followed by the struct's members.
* **The collection is empty, or every item is null:** a normal count, and no item bytes at all.

Example: `{ new Point(5), null }` → `0xC2 0x00 0x0A 0x40`.

Dictionaries with nullable struct values use the same count. Each entry is then `[key]`, followed by `0x40` or `0x00` plus the struct. When every value is null, a normal count is used and only the keys are written.

### Supported collection types
| Type | Supported |
|---|---|
| `T[]` | Yes |
| Jagged arrays (`T[][]`) | Yes. Each inner array is written as an item. |
| Multi-dimensional arrays (`T[,]`) | No |
| `List<T>`, `HashSet<T>`, `Collection<T>`, `ObservableCollection<T>` | Yes |
| A class that inherits from `Collection<T>` | Only the items are written. The class's own properties are not. |
| `Dictionary<K,V>`, `SortedDictionary<K,V>` | Yes |
| `NameValueCollection` | Yes |
| `Queue<T>`, `Stack<T>` | No |
| `ReadOnlyCollection<T>`, immutable collections | No |
| Members typed as an interface (`IList<T>`, `IEnumerable<T>`, `IDictionary<K,V>`) | No |
| Non-generic collections (`ArrayList`, `Hashtable`) | No |
| `KeyValuePair<K,V>`, `Tuple<...>` | No |
| `ValueTuple<...>` | Yes, written as a struct |

---

# Versioned Classes

A class marked with `[BoisContract(Versioned = true)]` is written with its size in front. A reader can then skip members it doesn't know, so old and new versions of an app can read each other's data.

### The size prefix
The size prefix goes where a normal class writes its member count. The size is the number of bytes that follow the prefix.

| Size | Prefix |
|---|---|
| 0..63 | one byte: `0xC0 | size` |
| 64 or more | `0x01`, then the size as an unsigned var-int |
| Null object | `0x40` |

A versioned struct always has the size prefix, and it can't be null.

### Telling the formats apart
The first byte of an object tells a versioned reader which format it is reading:

| First byte | Meaning |
|---|---|
| `0xC0` to `0xFF` | Versioned, short size |
| `0x01` | Versioned, long size |
| `0x40` | Null |
| `0x80` to `0xBF` | Old, non-versioned format. The member count is `byte & 0x3F`. |
| `0x00` | Old, non-versioned format. The member count is the var-int that follows. |
| Anything else | Invalid data |

So a versioned reader can read data written before the class was versioned. Member 1 of the old data goes into slot 1, member 2 into slot 2, and so on.

### Slots
Each member has a number from `[BoisMember(n)]`. These numbers are its *slots*.

* Slots are written in order, 1, 2, 3 and so on.
* A reserved slot (`[BoisReserved(n, typeof(T))]`) is written as the shortest value of its type:
  * a built-in type: its default value, for example `0x00` for `int`, and `0x40` for `string` or `int?`;
  * a class, collection or nullable type, or `BoisSkip.Contract`: `0x40`;
  * a struct: its default value.
* Reserved slots after the last member are not written at all.

### Reading
* The reader reads slots until it reaches the end given by the size.
* Slots missing from the data (data from an older version) keep the values the constructor gave them.
* Bytes left over at the end (slots from a newer version) are skipped.

### Base classes
A versioned base class is written as its own block, with its own size prefix. The block comes before the class's own slots:

`[size][base class block][own slots]`

This repeats for each base class up the chain. A versioned base class with no members writes the empty block `0xC0`.

A base class that is not versioned must have no members, and it writes nothing.

### Example
```csharp
[BoisContract(Versioned = true)]
public class Note
{
    [BoisMember(1)] public int Id { get; set; } = 7;
    [BoisMember(2)] public string Text { get; set; } = "ab";
}
```

| How it is written | Bytes |
|---|---|
| Versioned | `0xC4 0x0E 0x82 0x61 0x62`. The size is 4: `0x0E` is 7 as a zigzag var-int, and `0x82 0x61 0x62` is `"ab"`. |
| The same class, not versioned | `0x82 0x0E 0x82 0x61 0x62`. The count is 2. |
| As a member of another class | `0x00 0xC4 0x0E 0x82 0x61 0x62` |
| As an item of a `List<Note>` | `0xC4 0x0E 0x82 0x61 0x62` |
