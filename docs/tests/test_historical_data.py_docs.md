# test_historical_data.py

## File Metadata

- **Path**: `tests/test_historical_data.py`
- **Size**: 3,898 bytes
- **Lines**: 162
- **Type**: .py

## Original Source

```python
import databento
import pytest
from databento.common.constants import SCHEMA_STRUCT_MAP


def test_mbo_fields() -> None:
    """
    Test that columns match the MBO struct.
    """
    # Arrange
    struct = SCHEMA_STRUCT_MAP[databento.Schema.MBO]

    fields = set(f for f in dir(struct) if not f.startswith(("_", "pretty_")))
    fields.remove("record_size")
    fields.remove("size_hint")
    fields.remove("ts_index")

    # Act
    difference = fields.symmetric_difference(struct._ordered_fields)

    # Assert
    assert not difference


@pytest.mark.parametrize(
    "schema,level_count",
    [
        (databento.Schema.TBBO, 1),
        (databento.Schema.MBP_1, 1),
        (databento.Schema.MBP_10, 10),
    ],
)
def test_mbp_fields(
    schema: databento.Schema,
    level_count: int,
) -> None:
    """
    Test that columns match the MBP structs.
    """
    # Arrange
    struct = SCHEMA_STRUCT_MAP[schema]

    fields = set(f for f in dir(struct) if not f.startswith(("_", "pretty_")))
    fields.remove("record_size")
    fields.remove("size_hint")
    fields.remove("ts_index")

    # Act
    difference = fields.symmetric_difference(struct._ordered_fields)

    # Assert
    assert "levels" in difference

    # bid/ask size, price, ct for each level, plus the levels field
    assert len(difference) == 6 * level_count + 1


@pytest.mark.parametrize(
    "schema",
    [
        databento.Schema.OHLCV_1S,
        databento.Schema.OHLCV_1M,
        databento.Schema.OHLCV_1H,
        databento.Schema.OHLCV_1D,
    ],
)
def test_ohlcv_fields(
    schema: databento.Schema,
) -> None:
    """
    Test that columns match the OHLCV structs.
    """
    # Arrange
    struct = SCHEMA_STRUCT_MAP[schema]

    fields = set(f for f in dir(struct) if not f.startswith(("_", "pretty_")))
    fields.remove("record_size")
    fields.remove("size_hint")
    fields.remove("ts_index")

    # Act
    difference = fields.symmetric_difference(struct._ordered_fields)

    # Assert
    assert not difference


def test_trades_struct() -> None:
    """
    Test that columns match the Trades struct.
    """
    # Arrange
    struct = SCHEMA_STRUCT_MAP[databento.Schema.TRADES]

    fields = set(f for f in dir(struct) if not f.startswith(("_", "pretty_")))
    fields.remove("record_size")
    fields.remove("size_hint")
    fields.remove("ts_index")

    # Act
    difference = fields.symmetric_difference(struct._ordered_fields)

    # Assert
    assert not difference


def test_definition_struct() -> None:
    """
    Test that columns match the Definition struct.
    """
    # Arrange
    struct = SCHEMA_STRUCT_MAP[databento.Schema.DEFINITION]

    fields = set(f for f in dir(struct) if not f.startswith(("_", "pretty_")))
    fields.remove("record_size")
    fields.remove("size_hint")
    fields.remove("ts_index")

    # Act
    difference = fields.symmetric_difference(struct._ordered_fields)

    # Assert
    assert not difference


def test_imbalance_struct() -> None:
    """
    Test that columns match the Imbalance struct.
    """
    # Arrange
    struct = SCHEMA_STRUCT_MAP[databento.Schema.IMBALANCE]

    fields = set(f for f in dir(struct) if not f.startswith(("_", "pretty_")))
    fields.remove("record_size")
    fields.remove("size_hint")
    fields.remove("ts_index")

    # Act
    difference = fields.symmetric_difference(struct._ordered_fields)

    # Assert
    assert not difference


def test_statistics_struct() -> None:
    """
    Test that columns match the Statistics struct.
    """
    # Arrange
    struct = SCHEMA_STRUCT_MAP[databento.Schema.STATISTICS]

    fields = set(f for f in dir(struct) if not f.startswith(("_", "pretty_")))
    fields.remove("record_size")
    fields.remove("size_hint")
    fields.remove("ts_index")

    # Act
    difference = fields.symmetric_difference(struct._ordered_fields)

    # Assert
    assert not difference

```



## High-Level Overview

- Contains 7 function(s)
- Includes module imports
- Module purpose: Test that columns match the MBO struct.

## Detailed Walkthrough

### Imports

This file imports 3 module(s):

```python
import databento
import pytest
from databento.common.constants import SCHEMA_STRUCT_MAP
```
### Functions

#### `test_mbo_fields()`

Test that columns match the MBO struct.

#### `test_mbp_fields()`

Test that columns match the MBP structs.

#### `test_ohlcv_fields()`

Test that columns match the OHLCV structs.

#### `test_trades_struct()`

Test that columns match the Trades struct.

#### `test_definition_struct()`

Test that columns match the Definition struct.

#### `test_imbalance_struct()`

Test that columns match the Imbalance struct.

#### `test_statistics_struct()`

Test that columns match the Statistics struct.


## Usage Examples

Import from this module:

```python
from tests.test_historical_data import ...
```

## Related Files

- Imports from `databento`
- Imports from `databento.common.constants`

## Testing

This is a test file. Run with pytest.

---

*Generated by World's Best Repo Book Generator v1.0.0*
*Source commit: 65a6a8f07a3bc5f3cedab74042acc69568a94b08*
