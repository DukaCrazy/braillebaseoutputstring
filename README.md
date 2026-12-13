# braillebaseoutputstring 1.1.0

## JSON PATTERN
```JSON
[
    {
        "index": 0,
        "Letter": "a",
        "Braille": "⠁",
        "Binary": "000001",
        "Numbering": "1",
        "Unicode": "U+2801",
        "ReverseBraille": "⠈",
        "ReverseBinary": "001000",
        "ReverseNumbering": "4",
        "ReverseUnicode": "U+2808"
    },
    {
        "index": 1,
        "Letter": "b",
        "Braille": "⠃",
        "Binary": "000011",
        "Numbering": "1-2",
        "Unicode": "U+2803",
        "ReverseBraille": "⠘",
        "ReverseBinary": "011000",
        "ReverseNumbering": "4-5",
        "ReverseUnicode": "U+2818"
    },
    {
        "index": 2,
        "Letter": "c",
        "Braille": "⠉",
        "Binary": "001001",
        "Numbering": "1-4",
        "Unicode": "U+2809",
        "ReverseBraille": "⠉",
        "ReverseBinary": "001001",
        "ReverseNumbering": "1-4",
        "ReverseUnicode": "U+2809"
    }
]
```

## CSV PATTERN
```CSV
index,Letter,Braille,Binary,Numbering,Unicode,ReverseBraille,ReverseBinary,ReverseNumbering,ReverseUnicode
0,a,⠁,000001,1,U+2801,⠈,001000,4,U+2808
1,b,⠃,000011,1-2,U+2803,⠘,011000,4-5,U+2818
2,c,⠉,001001,1-4,U+2809,⠉,001001,1-4,U+2809
```

## XML PATTERN
```XML
<?xml version="1.0" encoding="utf-8"?>
<braille_output>
    <item>
        <index>0</index>
        <Letter>a</Letter>
        <Braille>⠁</Braille>
        <Binary>000001</Binary>
        <Numbering>1</Numbering>
        <Unicode>U+2801</Unicode>
        <ReverseBraille>⠈</ReverseBraille>
        <ReverseBinary>001000</ReverseBinary>
        <ReverseNumbering>4</ReverseNumbering>
        <ReverseUnicode>U+2808</ReverseUnicode>
    </item>
    <item>
        <index>1</index>
        <Letter>b</Letter>
        <Braille>⠃</Braille>
        <Binary>000011</Binary>
        <Numbering>1-2</Numbering>
        <Unicode>U+2803</Unicode>
        <ReverseBraille>⠘</ReverseBraille>
        <ReverseBinary>011000</ReverseBinary>
        <ReverseNumbering>4-5</ReverseNumbering>
        <ReverseUnicode>U+2818</ReverseUnicode>
    </item>
    <item>
        <index>2</index>
        <Letter>c</Letter>
        <Braille>⠉</Braille>
        <Binary>001001</Binary>
        <Numbering>1-4</Numbering>
        <Unicode>U+2809</Unicode>
        <ReverseBraille>⠉</ReverseBraille>
        <ReverseBinary>001001</ReverseBinary>
        <ReverseNumbering>1-4</ReverseNumbering>
        <ReverseUnicode>U+2809</ReverseUnicode>
    </item>
</braille_output>
```

## YAML PATTERN
```yaml
- index: 0
  Letter: "a"
  Braille: "⠁"
  Binary: "000001"
  Numbering: "1"
  Unicode: "U+2801"
  ReverseBraille: "⠈"
  ReverseBinary: "001000"
  ReverseNumbering: "4"
  ReverseUnicode: "U+2808"

- index: 1
  Letter: "b"
  Braille: "⠃"
  Binary: "000011"
  Numbering: "1-2"
  Unicode: "U+2803"
  ReverseBraille: "⠘"
  ReverseBinary: "011000"
  ReverseNumbering: "4-5"
  ReverseUnicode: "U+2818"

- index: 2
  Letter: "c"
  Braille: "⠉"
  Binary: "001001"
  Numbering: "1-4"
  Unicode: "U+2809"
  ReverseBraille: "⠉"
  ReverseBinary: "001001"
  ReverseNumbering: "1-4"
  ReverseUnicode: "U+2809"
```

## MARKDOWN PATTERN
```markdown
## Character -> Braille
### Text: abc
### Text: ['⠁', '⠃', '⠉']
### Text: ['⠉', '⠘', '⠈']
- **index:** 0
- **Letter:** a
- **Braille:** ⠁
- **Binary:** 000001
- **Numbering:** 1
- **Unicode:** U+2801
- **ReverseBraille:** ⠈
- **ReverseBinary:** 001000
- **ReverseNumbering:** 4
- **ReverseUnicode:** U+2808

- **index:** 1
- **Letter:** b
- **Braille:** ⠃
- **Binary:** 000011
- **Numbering:** 1-2
- **Unicode:** U+2803
- **ReverseBraille:** ⠘
- **ReverseBinary:** 011000
- **ReverseNumbering:** 4-5
- **ReverseUnicode:** U+2818

- **index:** 2
- **Letter:** c
- **Braille:** ⠉
- **Binary:** 001001
- **Numbering:** 1-4
- **Unicode:** U+2809
- **ReverseBraille:** ⠉
- **ReverseBinary:** 001001
- **ReverseNumbering:** 1-4
- **ReverseUnicode:** U+2809

- Thank you for using Braille Base.

```

## HTML PATTERN 0000
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Braille Base - HTML Generate</title>
  <style>
    table {      border-collapse: collapse;      width: 400px;      font-family: sans-serif;    }
    td {      border: 1px solid #000;      padding: 6px 10px;    }
    .cell-letter {      font-size: 48px;      text-align: center;      vertical-align: middle;      width: 100px;    }
  </style>
</head>
<body>
<div class="text-output">
<h2>Text</h2>
<p>abc</p>
</div>
<div class="read-braille-output">
<h2>Read Braille</h2>
<p>['⠁', '⠃', '⠉']</p>
</div>
<div class="read-braille-output">
<h2>Write Braille</h2>
<p>['⠉', '⠘', '⠈']</p>
</div>
<div class="braille-table-output">
    <h3>Letter 0</h3>
<table>
    <tr>    <td class="cell-letter" rowspan="10">a</td>
      <td colspan="2"><b>Read Braille</b></td>
      <tr>    <td>Braille:</td><td>⠁</td>  </tr>
      <tr>    <td>Binary:</td><td>000001</td>  </tr>
      <tr>    <td>Numbering:</td><td>1</td>  </tr>
      <tr>    <td>Unicode:</td><td>U+2801</td>  </tr>
      <tr>    <td colspan="2"><b>Write Braille</b></td>  </tr>
      <tr>    <td>Braille:</td><td>⠈</td>  </tr>
      <tr>    <td>Binary:</td><td>001000</td>  </tr>
      <tr>    <td>Numbering:</td><td>4</td>  </tr>
      <tr>    <td>Unicode:</td><td>U+2808</td>  </tr>
</tr>
</table>
<br>
    <h3>Letter 1</h3>
<table>
    <tr>    <td class="cell-letter" rowspan="10">b</td>
      <td colspan="2"><b>Read Braille</b></td>
      <tr>    <td>Braille:</td><td>⠃</td>  </tr>
      <tr>    <td>Binary:</td><td>000011</td>  </tr>
      <tr>    <td>Numbering:</td><td>1-2</td>  </tr>
      <tr>    <td>Unicode:</td><td>U+2803</td>  </tr>
      <tr>    <td colspan="2"><b>Write Braille</b></td>  </tr>
      <tr>    <td>Braille:</td><td>⠘</td>  </tr>
      <tr>    <td>Binary:</td><td>011000</td>  </tr>
      <tr>    <td>Numbering:</td><td>4-5</td>  </tr>
      <tr>    <td>Unicode:</td><td>U+2818</td>  </tr>
</tr>
</table>
<br>
    <h3>Letter 2</h3>
<table>
    <tr>    <td class="cell-letter" rowspan="10">c</td>
      <td colspan="2"><b>Read Braille</b></td>
      <tr>    <td>Braille:</td><td>⠉</td>  </tr>
      <tr>    <td>Binary:</td><td>001001</td>  </tr>
      <tr>    <td>Numbering:</td><td>1-4</td>  </tr>
      <tr>    <td>Unicode:</td><td>U+2809</td>  </tr>
      <tr>    <td colspan="2"><b>Write Braille</b></td>  </tr>
      <tr>    <td>Braille:</td><td>⠉</td>  </tr>
      <tr>    <td>Binary:</td><td>001001</td>  </tr>
      <tr>    <td>Numbering:</td><td>1-4</td>  </tr>
      <tr>    <td>Unicode:</td><td>U+2809</td>  </tr>
</tr>
</table>
<br>
</div>
<footer><p>Thank you for using Braille Base.</p></footer>
</body>
</html>
```

## HTML PATTERN 0001
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Braille Base - HTML Generate</title>
  <style>
    table {      border-collapse: collapse;      width: 400px;      font-family: sans-serif;    }
    td {      border: 1px solid #000;      padding: 6px 10px;    }
    .cell-letter {      font-size: 48px;      text-align: center;      vertical-align: middle;      width: 100px;    }
  </style>
</head>
<body>
<div class="text-output">
<h2>Text</h2>
<p>abc</p>
</div>
<div class="read-braille-output">
<h2>Read Braille</h2>
<p>['⠁', '⠃', '⠉']</p>
</div>
<div class="read-braille-output">
<h2>Write Braille</h2>
<p>['⠉', '⠘', '⠈']</p>
</div>
<div class="braille-table-output">
<table>
    <tr>    <td class="cell-letter" rowspan="3" colspan="2">a</td>
      <tr>    <td>Braille:</td><td>⠁</td>  </tr>
      <tr>    <td>Numbering:</td><td>1</td>  </tr>
</tr>
</table>
<br>
<table>
    <tr>    <td class="cell-letter" rowspan="3" colspan="2">b</td>
      <tr>    <td>Braille:</td><td>⠃</td>  </tr>
      <tr>    <td>Numbering:</td><td>1-2</td>  </tr>
</tr>
</table>
<br>
<table>
    <tr>    <td class="cell-letter" rowspan="3" colspan="2">c</td>
      <tr>    <td>Braille:</td><td>⠉</td>  </tr>
      <tr>    <td>Numbering:</td><td>1-4</td>  </tr>
</tr>
</table>
<br>
</div>
<footer><p>Thank you for using Braille Base.</p></footer>
</body>
</html>
```

## TEXT PATERN
```
Character -> Braille

Text: abc
Braille: ['⠁', '⠃', '⠉']
Reverse Braille: ['⠉', '⠘', '⠈']

index: 0
Letter: a
Braille: ⠁
Binary: 000001
Numbering List: 1
Unicode: U+2801
ReverseBraille: ⠈
ReverseBinary: 001000
ReverseNumbering: 4
ReverseUnicode: U+2808
----------------------------------------

index: 1
Letter: b
Braille: ⠃
Binary: 000011
Numbering List: 1-2
Unicode: U+2803
ReverseBraille: ⠘
ReverseBinary: 011000
ReverseNumbering: 4-5
ReverseUnicode: U+2818
----------------------------------------

index: 2
Letter: c
Braille: ⠉
Binary: 001001
Numbering List: 1-4
Unicode: U+2809
ReverseBraille: ⠉
ReverseBinary: 001001
ReverseNumbering: 1-4
ReverseUnicode: U+2809
----------------------------------------

Thank you for using Braille Base.
```
