### What are primitives?
Primitives are any type of data in it's simplest form, for example integers (numbers), Characters, Strings, etc.


### Integer Primitives
In this section, you will find most primitives prefixed with an 'i' or a 'u', this is essentially a letter to know if a number can be negative or not (i)signed or (u)nsigned. Essentially consider an (u)nsigned 8 bit integer (u8), and an (i)signed 8 bit integer (i8):
- the (i)signed integer is signed therefore it can hold 8 bits worth shared over negative and positive equally:
+ This is why it can hold -128 to -1 and 0 to 127 (0 counts as a bit so 128 is not within it's range)
- the (u)nsigned integer is unsigned therefore it can hold 8 bits worth positive only:
+ This is why it can hold 0 to 255 (0 counts as a bit still)

| Type     | Bit Size | Signed/Unsigned | Min Value             | Max Value               |
|----------|----------|-----------------|-----------------------|-------------------------|
| `i8`     | 8        | Signed          | -128                  | 127                     |
| `u8`     | 8        | Unsigned        | 0                     | 255                     |
| `i16`    | 16       | Signed          | -32,768               | 32,767                  |
| `u16`    | 16       | Unsigned        | 0                     | 65,535                  |
| `i32`    | 32       | Signed          | -2,147,483,648        | 2,147,483,647           |
| `u32`    | 32       | Unsigned        | 0                     | 4,294,967,295           |
| `i64`    | 64       | Signed          | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |
| `u64`    | 64       | Unsigned        | 0                     | 18,446,744,073,709,551,615 |
| `size_t` | Platform-Dependent | Unsigned | 0                     | Depends on architecture |

---
* size_t is u32 on 32 bit platforms and u64 on 64bit platforms

### So which Int should I pick?
Unless you are in a situation where you specifically need to think about int size, use Maven's default integers (i32)!

### String/Character Primitives
... do after classes

