The [features](Features) yield the following requirements for data.

## Users

Fields:

- D01: name (F27)
- D02: email (F03)
- D03: password hash (F01)

## Locations

Fields:

- D04: id
- D05: name (F07)

## LocationEvents

Because F18, F21, F22.
Also a way to implement F28 if indexed on location id

Fields:

- D06: time (F21)