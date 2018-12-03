this documentation describes the format of dimension

## Dimension Vector

1. Dimension vector is to hold all dimension values and their validities before sort and reduction phase.
2. Dimension value size can be 1 (int8), 2 (int16), 4 (int32, float) bytes. 
3. For each row, the dimension values will 
4. Each row will have the validity bytes (1 byte for each dimension value to represent True/False) following dimension values
5. Each row will be padded into 4-byte multiple

## Dimension Row Format
```
| dim1 | dim2 | dim3  | validity1 | validity2 | validity3|
```

eg.

| citi_id (uint16) | status (uint16) | vvid (uint32) |
| ---------------  | --------------- | ------------- |
|1|0|1|
|2|1|null|
|1|null|2|
|null|null|3

will be packed into

|1(int32)|0(int16)|1(int16)|true(int8)|true(int8)|true(int8)|padding|
| ------ | ------ | ------ | -------- | -------- | -------- | ----- |
|0|1|2|false|true|true|padding|
|2|0|1|true|false|true|padding|
|3|0|0|true|fasle|false|padding|

The total bytes used for each row in the example is 4 + 2 + 2 + 1 * 3 = 11 + 5(padding) = 16
