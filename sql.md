# Data Types
To store `string` data in sql we have below types
1. char - size
2. varchar - size
3. nvarchar - size
4. text

## char(size)
Example we define char(10), the meaning is the column will strore max 10 chars.
Name : char(10)
```
abcdefghijkl - 12 chrs
1234567890 - max store 10
```
```
abcd - 4 chars
1234567890 - 10 chars
```
Char always occupied the space what we defined in size, no matter there is value or not

## varchar(size)
This is same as `char type` the only difference is it will not occupie the space if data is less that it defined size
```
size: 10
1234567890 - ok
12 - ok with size 2
```
This type is support only `ASCII` chars

## nvarchar(size)
This is same as varchar, the only difference is it will support `UNICODE` chars.

## text & ntext
`text` is same as `varchar`
`ntext` is same as `nvarchar`
but there is no size limit

## bit
`bit` type know as `boolean` type, which will store TRUE(1)/FALSE(0) value