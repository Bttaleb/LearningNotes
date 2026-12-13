A set of integer types guaranteed to be the same size on any architecture

| Name          | Fixed Size      | Fixed Range             |
| ------------- | --------------- | ----------------------- |
| std::int8_t   | 1 byte signed   | -128 to 127             |
| std::uint8_t  | 1 byte unsigned | 0 to 255                |
| std::int16_t  | 2 byte signed   | -32,768 to 32,767       |
| std::uint16_t | 2 byte unsigned | 0 to 65,535             |
| std::int32_t  | 4 byte signed   | -2.1b to 2.1b           |
| std::uint32_t | 4 byte unsigned | 0 to 4.2m               |
| std::int64_t  | 8 byte signed   | -9.2•10^17 to 9.2•10^17 |
- Modern compilers treat `std::int8_t` and `std::uint8_t` as a `signed cyhar` and `unsigned char` respectively
- Fixed-width integers don't define new types, but are just aliases for existing integral types
	on a system where `int` is 16-bits (and `long` is 32-bits), `std::int32_t` will be an alias for long instead
### Best Practices for integral types
- Prefer `int` when the size of the integer doesn't matter (asking for age or counting)
- Prefer `std::int#_t` when storing a quantity that needs a guaranteed range
- Prefer `std::uint#_t` when doing bit manipulation or well-defined wrap-around behavior is required (cryptography or random number generation)
**Avoid the following when possible**
- `short` and `long` integers (prefer a fixed-width int type instead)
- The fast & least integral types (prefer a fixed-width int type instead)
- Unsigned types for holding quantities (prefer a signed integer type instead)
- The 8-bit fixed-width integer types (prefer a 16-bit fixed-width int type instead)
- Any compiler specific fixed-width integers

## What is std::size_t (a typedef)
An alias for an implementation-defined *unsigned* integral type, the compiler decides if `std::size_t` is an unsigned `int`, `long`, `long long`, etc,
