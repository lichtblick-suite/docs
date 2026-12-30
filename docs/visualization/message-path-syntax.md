---
title: Message Path Syntax
description: Access, filter, slice, and transform message fields inline using message paths, arithmetic operators, and math functions.
keywords: [message path, syntax, math, expressions, arithmetic, operators, functions, derivative, plot, filter, slice, ros]
---

# Message Path Syntax

In Lichtblick, message path syntax lets you select specific data inside your messages and transform numeric fields inline with arithmetic operators and math functions.

## Topics and Fields

Consider a message published on the `/my_models` topic:

```json
{
  "total": 4,
  "objects": [
    { "width": 10, "height": 20 },
    { "width": 15, "height": 30 },
    { "width": 20, "height": 40 },
    { "width": 25, "height": 50 }
  ]
}
```

To display all messages for this topic, simply use the topic name:

```javascript
/my_models =>
{
  total: 4,
  objects: [
    { width: 10, height: 20 },
    { width: 15, height: 30 },
    { width: 20, height: 40 },
    { width: 25, height: 50 }
  ]
}
```

To access nested fields, append the field name using dot notation:

```javascript
/my_models.total => 4
```

When typing in a message path input field, a list of matching autocomplete options will appear, including any topics or nested fields that contain the input text.

### Indexing into an Array

To access specific elements within an array, use bracket notation with the desired index:

```javascript
/my_models.objects[1].width => 15
/my_models.objects[-1].width => 25
```

## Slices

Consider a message on the `/my_options` topic:

```json
{
  "colors": [
    { "r": 10, "g": 20, "b": 100 },
    { "r": 15, "g": 30, "b": 50 },
    { "r": 20, "g": 40, "b": 20 },
    { "r": 25, "g": 50, "b": 70 },
    { "r": 30, "g": 60, "b": 90 }
  ],
  "numbers": [3, 5, 7, 9, 10]
}
```

Slices allow you to retrieve a subset of values:

```javascript
/my_options.colors[1:3] => [{ r: 15, g: 30, b: 50 }, { r: 20, g: 40, b: 20 }]
/my_options.numbers[-2:] => [9, 10]
```

When using dot notation after an array of objects, you can retrieve a specific field across all elements:

```javascript
/my_options.colors[1:3].r => [15, 20, 25]
/my_options.colors[:].g => [20, 30, 40, 50, 60]
```

### Using Variables in Slices

To slice based on variables, prefix the variable name with `$`. For example, defining `start` as `3` and `end` as `5`:

```javascript
/my_options.colors[$start:$end] => [{ r: 25, g: 50, b: 70 }, { r: 30, g: 60, b: 90 }]
/my_options.colors[$start:$end].b => [70, 90]
/my_options.numbers[$start:$end] => [9, 10]
```

## Filters

Consider messages on the `/my_books` topic:

**Message 1:**

```json
{
  "stats": {
    "pages": 100,
    "author": "Beatrice Potter"
  },
  "readers": [
    { "id": 1, "name": "John", "currentlyReading": true },
    { "id": 2, "name": "Mary", "currentlyReading": false },
    { "id": 3, "name": "Scott", "currentlyReading": true }
  ]
}
```

**Message 2:**

```json
{
  "stats": {
    "pages": 210,
    "author": "Tommy \"Two Gun\" Simon"
  },
  "readers": [
    { "id": 4, "name": "Anna", "currentlyReading": true },
    { "id": 5, "name": "Patrick", "currentlyReading": false },
    { "id": 6, "name": "Richard", "currentlyReading": false }
  ]
}
```

To filter messages based on field values (booleans, numbers, or strings), use comparison operators like `==`, `!=`, `<`, `<=`, `>`, and `>=`.

Apply filters within curly braces `{}` to select only matching messages:

```javascript
/my_books{stats.pages>200} =>
{
  stats: {
    pages: 210,
    author: "Tommy \"Two Gun\" Simon"
  }
}
```

### Filtering on Nested Fields

To filter messages using nested fields:

```javascript
/my_books{stats.pages>200} =>
{
  stats: {
    pages: 210,
    author: "Tommy \"Two Gun\" Simon"
  }
}
```

### Using Variables to Filter

Filters can be dynamic using variables. If `minPages` is set to `150`:

```javascript
/my_books{stats.pages>$minPages} =>
{
  stats: {
    pages: 210,
    author: "Tommy \"Two Gun\" Simon"
  }
}
```

### Using Multiple Filters

You can apply multiple conditions at once:

```javascript
/my_books.readers[:]{id==1}{isCurrentlyReading==true}.name =>
  "John" // message 1
  // No value returned for message 2

/my_books.readers[:]{id==1}{isCurrentlyReading==false}.name =>
  // No value returned for message 1
  // No value returned for message 2

/my_books.readers[:]{id==5}{isCurrentlyReading==false}.name =>
  // No value returned for message 1
  "Patrick" // message 2
```

### Other Considerations

- If a filter references a field that does not exist, the message is ignored.
- Filters can be used to refine queries dynamically, improving data handling efficiency.
- Brackets `[ ]` are used to reference specific elements in arrays while `{ }` applies conditions on message selection.
- Quotation marks in strings are not escaped, but you can use either single or double quotes to represent most values:

```javascript
/my_books{stats.author=='Tommy "Two Gun" Simon'}.readers[:].name =>
  // No value returned for message 1
  ["Dana", "Ethan", "Frank"] // message 2
```

- Variables are restricted to slicing and filtering within message paths and cannot be used as standalone arithmetic operands.

## Math Operations and Expressions

You can combine message paths, numeric constants, arithmetic operators, and math functions to transform data inline—without writing a [User Script](./panels/user-scripts.md). Use expressions to convert units, compute errors between two fields in the same message, normalize angles, or differentiate a signal over time.

### Walkthrough Example

Consider a message published on the `/telemetry` topic:

```json
{
  "speed_mps": 10,
  "target_speed_mps": 12.5,
  "yaw_rate_rad": 0.5235987755982988,
  "heading_deg": -30,
  "stamp_ns": 1700000000500000000,
  "motors": [
    { "id": "front_left", "temp_c": 45 },
    { "id": "front_right", "temp_c": 50 }
  ]
}
```

You can evaluate inline expressions directly in supported panels:

```text
/telemetry.speed_mps * 3.6                                   => 36
abs(/telemetry.target_speed_mps - /telemetry.speed_mps)      => 2.5
/telemetry.yaw_rate_rad.degrees().round()                    => 30
/telemetry.heading_deg % 360                                 => 330
/telemetry.motors[:]{id=="front_right"}.temp_c * 1.8 + 32    => 122
```

### Common Robotics Recipes

| Goal | Expression |
| --- | --- |
| **Convert `m/s` to `km/h`** | `/odom.twist.twist.linear.x * 3.6` |
| **Convert `°C` to `°F`** | `/sensor.temperature * 1.8 + 32` |
| **Convert radians to degrees** | `/imu.angular_velocity.z.degrees()` |
| **2D ground speed magnitude** | `sqrt(/odom.twist.twist.linear.x ** 2 + /odom.twist.twist.linear.y ** 2)` |
| **Actuator tracking error** | `abs(/motor.commanded_speed - /motor.measured_speed)` |
| **Wrap angle into `[0, 360)`** | `/heading.degrees % 360` |
| **Convert `uint64` nanoseconds to seconds** | `/imu.stamp_ns * 1e-9` |
| **Scale a filtered array item** | `/diagnostics.status[:]{hardware_id=="motor_left"}.temperature * 0.1` |
| **Position to velocity (Plot only)** | `(/odom.pose.pose.position.x).derivative()` |

### Arithmetic Operators and Precedence

Operators evaluate from highest (`1`) to lowest (`5`) precedence:

| Precedence | Operators | Associativity | Description and Example |
| --- | --- | --- | --- |
| **1 (highest)** | `( ... )`, `.fn(...)` | Left-to-right | Grouping and suffix function calls: `(/a.x - /a.y).abs()` |
| **2** | `**` | Right-to-left | Exponentiation: `/vel.x ** 2`, `2 ** 3 ** 2` (`512`) |
| **3** | `+x`, `-x` | Right-to-left | Unary plus and negation: `-/imu.accel.z` |
| **4** | `*`, `/`, `%` | Left-to-right | Multiplication, division, floored modulo: `/heading.deg % 360` |
| **5 (lowest)** | `+`, `-` | Left-to-right | Addition and subtraction: `/motor.cmd - /motor.meas` |

Keep these operator rules in mind:

- **Put a space before `-` after a path.** Hyphens are valid inside unquoted ROS topic and field names (such as `/front-camera.frame-id`). Write `/sensor.temp - 273.15` with spaces around `-`; without a space, `/sensor.temp-273` is parsed as a field named `temp-273`.
- **Exponentiation binds tighter than unary `-`.** `-2 ** 3` evaluates as `-(2 ** 3) = -8`. Add parentheses when raising a negative value to a power: `(-2) ** 3`.
- **Modulo (`%`) uses floored division.** The result always takes the sign of the divisor rather than truncating toward zero. For example, `-30 % 360` returns `330`, which wraps negative angles cleanly into `[0, 360)`.

### Numeric Literals

Expressions support both exact integers and floating-point literals:

| Literal Type | Formats | Examples |
| --- | --- | --- |
| **Exact integer (`bigint`)** | Decimal (no leading `0`), hex (`0x`), binary (`0b`), octal (`0o`) | `42`, `1_000_000`, `0xFF`, `0b1010_0001`, `0o377` |
| **Floating-point (`number`)** | Decimal point or scientific notation (`e` / `E`) | `3.6`, `.5`, `1.0`, `1e-9`, `2.5E+3` |

You can place single underscores (`_`) between digits to make large constants easier to read (for example, `1_000_000_000`). Decimal integers cannot start with a leading zero (such as `0123`); use `0o` for octal values.

### Math Functions

#### Calling Styles

Every math function supports three equivalent syntaxes so you can either chain transforms left-to-right or write standard mathematical notation:

1. **Suffix (method) call** — chain on a message path or parenthesized expression:

   ```text
   /imu.angular_velocity.z.abs()
   (/motor.cmd - /motor.meas).abs()
   /wheel.speed.mul(3.6).round()
   ```

2. **Prefix call** — pass expressions as arguments:

   ```text
   abs(/motor.cmd - /motor.meas)
   sqrt(/vel.x ** 2 + /vel.y ** 2)
   mul(/wheel.speed, 3.6)
   ```

3. **Legacy `.@` modifier** — supported for backward compatibility with existing layouts:

   ```text
   /imu.angular_velocity.z.@abs
   /imu.angular_velocity.z.@deg2rad
   /odom.pose.pose.position.x.@derivative
   ```

   :::note
   When you attach a legacy scalar `.@` modifier directly to an unfiltered array slice (such as `/scan.ranges[:].@abs`), Lichtblick applies the modifier to each element in the slice. General arithmetic expressions evaluate to a single scalar value per message.
   :::

#### Scalar Functions (1 Input)

| Function | Suffix / Prefix | Description |
| --- | --- | --- |
| **`abs`** | `x.abs()` / `abs(x)` | Absolute value (`\|x\|`). Preserves `bigint` for integer inputs. |
| **`negative`** | `x.negative()` / `negative(x)` | Negates the value (`-x`). Preserves `bigint` for integer inputs. |
| **`sign`** | `x.sign()` / `sign(x)` | Sign of `x`: returns `-1`, `0`, or `1`. |
| **`round`** | `x.round()` / `round(x)` | Rounds to the nearest integer (`Math.round`). Preserves `bigint` for integer inputs. |
| **`ceil`** | `x.ceil()` / `ceil(x)` | Smallest integer greater than or equal to `x`. Preserves `bigint` for integer inputs. |
| **`trunc`** | `x.trunc()` / `trunc(x)` | Removes fractional digits toward zero. Preserves `bigint` for integer inputs. |
| **`sqrt`** | `x.sqrt()` / `sqrt(x)` | Square root (`√x`). Returns `NaN` when `x < 0`. |
| **`log`** | `x.log()` / `log(x)` | Natural logarithm (`ln(x)`). |
| **`log1p`** | `x.log1p()` / `log1p(x)` | Natural logarithm of `1 + x` (`ln(1 + x)`), accurate near `0`. |
| **`log2`** | `x.log2()` / `log2(x)` | Base-2 logarithm (`log2(x)`). |
| **`log10`** | `x.log10()` / `log10(x)` | Base-10 logarithm (`log10(x)`). |
| **`sin`** | `x.sin()` / `sin(x)` | Sine (`x` in radians). |
| **`cos`** | `x.cos()` / `cos(x)` | Cosine (`x` in radians). |
| **`tan`** | `x.tan()` / `tan(x)` | Tangent (`x` in radians). |
| **`asin`** | `x.asin()` / `asin(x)` | Inverse sine in radians (`[-π/2, π/2]`). |
| **`acos`** | `x.acos()` / `acos(x)` | Inverse cosine in radians (`[0, π]`). |
| **`atan`** | `x.atan()` / `atan(x)` | Inverse tangent in radians (`[-π/2, π/2]`). |
| **`degrees`** / **`rad2deg`** | `x.degrees()` / `degrees(x)` | Converts radians to degrees (`x * 180 / π`). `rad2deg` is an alias. |
| **`radians`** / **`deg2rad`** | `x.radians()` / `radians(x)` | Converts degrees to radians (`x * π / 180`). `deg2rad` is an alias. |

#### Two-Argument Arithmetic Functions

These functions mirror `+`, `-`, `*`, and `/` and are convenient when chaining suffix calls:

| Function | Suffix Syntax | Prefix Syntax | Equivalent Operator |
| --- | --- | --- | --- |
| **`add`** | `x.add(y)` | `add(x, y)` | `x + y` |
| **`sub`** | `x.sub(y)` | `sub(x, y)` | `x - y` |
| **`mul`** | `x.mul(y)` | `mul(x, y)` | `x * y` |
| **`div`** | `x.div(y)` | `div(x, y)` | `x / y` |

#### Time-Series Function (`derivative`)

| Function | Syntax | Supported Panel | Description |
| --- | --- | --- | --- |
| **`derivative`** | `expr.derivative()`, `derivative(expr)`, `path.@derivative` | [Plot](./panels/plot-panel.md) only | Computes the discrete rate of change (`Δy / Δx`) between consecutive data points. |

`derivative` operates across consecutive messages in a series rather than on a single message:

- **Outermost position only**: Apply `derivative` at the end of the expression. Write `(/odom.pose.pose.position.x * 100).derivative()`, not `/odom.pose.pose.position.x.derivative() * 100`.
- **Requires a topic path**: Constant-only inputs such as `(5).derivative()` are invalid.
- **Plot panel only**: Panels that inspect one message at a time reject `derivative` during input validation.

### Rules, Edge Cases, and Precision

- **Single topic per expression**: All message paths in an expression must belong to the **same topic** (for example, `/odom.twist.twist.linear.x` and `/odom.twist.twist.linear.y`). Expressions that reference two different topics (such as `/topic_a.x + /topic_b.y`) are rejected because topics publish asynchronously.
- **Supported field types**: Path leaves in math expressions must resolve to numeric primitives (`int8`, `uint8`, `int16`, `uint16`, `int32`, `uint32`, `int64`, `uint64`, `float32`, `float64`) or `Time` / `Duration` structs (`{ sec, nsec }`, converted automatically to seconds).
- **Slices and filters inside expressions**: Single-element indices (`/scan.ranges[0] * 100`) and filtered slices that match **one** element (`/diagnostics.status[:]{hardware_id=="motor_left"}.temperature * 1.8 + 32`) are supported. If a filtered slice matches zero elements or multiple elements on a message, no value is emitted for that message. Unfiltered multi-element slices (`/scan.ranges[:] * 2`) are rejected.
- **Variables (`$var`)**: You can use [variables](./variables.md) inside array indices, slices, and filters within an expression (for example, `/objects.items[:]{id==$target_id}.speed * 3.6`), but not as standalone math operands (`/wheel.speed * $gain` is invalid).
- **Missing fields, `NaN`, and `±Infinity`**:
  - If any referenced field is missing or `undefined` on a message, the expression produces no output for that message.
  - Division by zero (`1 / 0 => Infinity`, `0 / 0 => NaN`) and out-of-domain calls (`sqrt(-1) => NaN`) follow IEEE 754 rules. **Raw Messages** displays the resulting value directly, while **Plot** renders `NaN` and `±Infinity` as clean line gaps so spikes do not distort the y-axis scale.
- **64-bit integer (`bigint`) precision**:
  - `int64` and `uint64` fields stay exact `bigint` values across integer `+`, `-`, `*`, `%`, `abs`, `negative`, `ceil`, `round`, `trunc`, and bounded non-negative `**` (exponent `<= 64` and `|base| <= 2^64 - 1`).
  - Scaling `bigint` nanosecond timestamps to seconds (such as `/imu.stamp_ns / 1_000_000_000` or `/imu.stamp_ns * 1e-9`) splits quotient and remainder before converting to `float64`, preserving sub-microsecond precision.

### Panel Support

| Panel | Inline Math & Functions | Notes |
| --- | --- | --- |
| **[Plot](./panels/plot-panel.md)** | Yes (plus `derivative`) | Supports y-axis and custom x-axis expressions, `.derivative()`, and constant reference lines (such as `9.81`). Renders `NaN` and `±Infinity` as line gaps. |
| **[Raw Messages](./panels/raw-messages-panel.md)** | Yes | Evaluates scalar expressions live and in **Diff mode**. |
| **[Gauge](./panels/gauge-panel.md)** | Yes | Displays the evaluated numeric scalar on the dial. |
| **[Indicator](./panels/indicator-panel.md)** | Yes | Evaluates threshold rules against the computed value. |
| **[State Transitions](./panels/state-transitions-panel.md)** | Yes | Tracks discrete state timelines from integer expressions (such as `/status.code % 10`). |
| **Table** / **Pie Chart** | Yes | Evaluates scalar expressions per incoming message. |

### Message Path Expressions vs. User Scripts

| Capability | Message Path Expressions | [User Scripts](./panels/user-scripts.md) |
| --- | --- | --- |
| **Unit conversions & scaling** (`/speed * 3.6`, `.degrees()`) | Recommended | Supported |
| **Combine fields from the same message** (`abs(/m.cmd - /m.meas)`) | Recommended | Supported |
| **Point-to-point derivative in Plot** (`.derivative()`) | Recommended | Supported |
| **Join fields across multiple topics** (`/topic_a.x - /topic_b.x`) | Not supported | Required |
| **Stateful filters & moving averages across messages** | Not supported | Required |
| **Publish custom schemas or 3D markers** | Not supported | Required |
