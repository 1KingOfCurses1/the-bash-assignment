# ci pipeline assignment

**Course:** 2XC3 Software Development Basics 

**Date:** October 23, 2025 

**Student:** Shan Truong 

---

# 🍼 bn – Baby Name Finder (v1.0.0)

A Bash utility that displays the most popular baby names for a given year using official U.S. Social Security baby name data files.  
It supports both direct and interactive modes, custom ranking ranges, and gender filtering.

---

## 📘 Overview

`bn` allows users to view the most popular baby names by year, gender, and rank range.  
It reads data from text files named `yobYYYY.txt` located in the `us_baby_names/` directory,  
where each line follows the format:

```
Name,Gender,Count
```

Example:
```
John,M,9655
Mary,F,7065
```

---

## ⚙️ Features

✅ Supports **male (M/m)**, **female (F/f)**, and **both (B/b)** genders  
✅ Display the **top N** names (1–100) for a given year  
✅ Handles **input validation** and **error reporting** gracefully  
✅ Includes an **interactive mode** for repeated queries  
✅ Fully compatible with automated testing (e.g., `test_script`)  
✅ Provides detailed help output with the `--help` flag

---

## 🧭 Usage

```bash
bn [<num: 1-100>] [<gender: f|F|m|M|b|B>]
bn --help
```

### Arguments

| Argument | Description |
|-----------|-------------|
| `<num>` | Display the top `<num>` names (1–100). Defaults to 5 if omitted. |
| `<gender>` | Specify gender: `m` (male), `f` (female), or `b` (both). Defaults to both if omitted. |
| `--help` | Displays usage information and exits. |

---

## 💬 Interactive Mode

Running `bn` with no arguments **enters interactive mode**.  
This mode also activates when **no year is passed via standard input (stdin)**.

In interactive mode, you can type a year (one per line) and view results repeatedly.

Example:
```bash
$ bn
1890
Top 5 male names in 1890
1: John
2: William
3: James
4: Charles
5: George
Top 5 female names in 1890
1: Mary
2: Anna
3: Emma
4: Elizabeth
5: Margaret
```

You can also use interactive mode with parameters:
```bash
$ bn 2 f
2000
Top 2 female names in 2000
1: Emily
2: Hannah
```

**To exit interactive mode:**
- Press `Ctrl+D` (End-of-File)
- Or `Ctrl+C` (Terminate)

---

## 📂 Directory Structure

```
the-bash-assignment-1KingOfCurses1/
│
├── bn                  # Main Bash script
├── test_script         # Automated testing script
├── us_baby_names/      # Folder containing yobYYYY.txt files
│   ├── yob1880.txt
│   ├── yob1881.txt
│   └── ...
└── .github/workflows/
    └── ci.yml          # GitHub Actions workflow
```

---

## 🧪 Testing

You can run the automated test suite with:

```bash
./test_script
```

This will validate:
- Correct output for valid inputs
- Proper error handling
- Return codes
- Edge cases (invalid years, parameters, etc.)

Results are printed to the terminal and exported to a text file in the CI workflow.

---

## 🚨 Error Codes

| Exit Code | Description |
|------------|--------------|
| 0 | Successful execution |
| 1 | Too many parameters or extra parameter |
| 2 | Invalid parameter |
| 3 | Badly formatted year (not exactly 4 digits) |
| 4 | No data available for the given year |

---

## 📄 Examples

```bash
bn 1 m <<<1890
# → Top male name in 1890: John

bn 1 b <<<1890
# → Top male name in 1890: John
# → Top female name in 1890: Mary

bn 2 <<<2000
# → Top 2 male names in 2000
#    1: Jacob
#    2: Michael
# → Top 2 female names in 2000
#    1: Emily
#    2: Hannah

bn M <<<1880
# → Top 5 male names in 1880
#    1: John
#    2: William
#    ...
```

---

## 🧰 Dependencies

- Bash (v4.0+)
- Standard GNU tools (`grep`, `sort`, `head`, `cut`, `nl`)

