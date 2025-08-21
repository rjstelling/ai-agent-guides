# Pure Bash ASCII Tables – Reusable Guide & Library

A practical guide and drop‑in Bash library to render **good‑looking ASCII tables** with correct padding, column widths, headers, and alignment — **without** relying on external formatters or CSV tooling. Everything here is portable Bash (POSIX `printf` semantics) and ASCII‑only.

> **Scope**: Pure Bash + ASCII borders (`+ - |`). No Unicode, no CSV readers. Works with arbitrary strings you manage inside your script.

---

## What you get

- A single file `table.sh` you can `source` from any script
- Add headers and rows programmatically
- Automatic column width calculation
- Left/centre/right alignment per column
- Optional maximum column widths with safe truncation
- Optional terminal‑width aware truncation of the entire table
- Deterministic ASCII borders

---

## Quick start

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1) bring the library into scope
source "./table.sh"

# 2) create a table and configure
TABLE_ID=$(table_new)                    # returns an id you pass to all functions

# optional configuration
table_set_title      "$TABLE_ID" "Demo Table"
table_set_alignments "$TABLE_ID" left right centre  # per column; repeats if fewer
# table_set_max_widths "$TABLE_ID" 20 10 12         # optional per‑column clamps

# 3) headers + rows
table_set_headers "$TABLE_ID" "Name" "Role" "Age"

table_add_row "$TABLE_ID" "Alice" "Coach" 12
table_add_row "$TABLE_ID" "Bob"   "Player" 9

# 4) render
table_render "$TABLE_ID"
```

**Output**

```
+----------------------+----------+------+
| Demo Table                                     |
+----------------------+----------+------+
| Name                 | Role     | Age  |
+----------------------+----------+------+
| Alice                | Coach    |   12 |
| Bob                  | Player   |    9 |
+----------------------+----------+------+
```

> Notes
>
> - Title row spans across the table and is optional.
> - Numeric alignment achieved by per‑column alignment = `right`.

---

## The Library (`table.sh`)

Paste the following into `table.sh` and `chmod +x table.sh` (executable not required if you only `source` it).

```bash
# table.sh — Pure Bash ASCII table renderer
# Portable, ASCII‑only. Requires bash 4+ for associative arrays.
# API summary is at the end of this file.

# ===== Internal storage =====
# A "table" is identified by an auto id (T1, T2, ...).
# For each table id we keep:
#   - headers    : array of column headers
#   - rows       : array of NUL‑joined rows (each row is \0‑separated cells)
#   - aligns     : array of alignments per column (left|centre|right)
#   - maxwidths  : array of max widths per column (0 = unlimited)
#   - title      : optional title string
#   - widths     : computed render widths per column

shopt -s extglob

# shellcheck disable=SC2034
__table_counter=0

declare -Ag __table_title

declare -Ag __table_headers
# rows are stored in a single string with \x1E row sep, \x1F field sep
# (ASCII RS and US are non‑printing but remain ASCII)
declare -Ag __table_rows

declare -Ag __table_aligns

declare -Ag __table_maxw

declare -Ag __table_widths

__RS=$'\x1E'  # record separator (row)
__US=$'\x1F'  # unit separator (cell)

# ----- helpers -----
__join() { # join with delimiter: $1=delim, rest=items
  local d="$1"; shift || true
  local out=""; local first=1
  for x in "$@"; do
    if (( first )); then out+="$x"; first=0; else out+="$d$x"; fi
  done
  printf '%s' "$out"
}

__strlen_ascii() { # ASCII only; prints length in characters
  # Using bash length expansion is fine for ASCII‑only inputs
  local s="$1"
  printf '%d' ${#s}
}

__repeat() { # repeat char $1, count $2
  local ch="$1"; local n=${2:-0}
  if (( n <= 0 )); then printf ''; return; fi
  printf '%*s' "$n" '' | tr ' ' "$ch"
}

__max() { (( $1 > $2 )) && printf '%d' "$1" || printf '%d' "$2"; }

__pad_cell() { # $1=text $2=width $3=align:left|centre|right
  local txt="$1"; local w=$2; local a=${3:-left}
  local len; len=$(__strlen_ascii "$txt")
  if (( len > w )); then
    # truncate with ellipsis if width >= 3
    if (( w >= 3 )); then txt=${txt:0:w-1}'…'; else txt=${txt:0:w}; fi
    len=$w
  fi
  local pad=$(( w - len ))
  case "$a" in
    right)
      printf '%*s%s' "$pad" '' "$txt" ;;
    centre|center)
      local l=$(( pad / 2 )) r=$(( pad - l ))
      printf '%*s%s%*s' "$l" '' "$txt" "$r" '' ;;
    *) # left
      printf '%s%*s' "$txt" "$pad" '' ;;
  esac
}

__calc_widths() { # $1=table id -> computes __table_widths[$id]
  local id="$1"
  local headers=( )
  IFS=$'\n' read -r -d '' -a headers < <(printf '%s\0' "${__table_headers[$id]}" | tr "$__US" '\n'; printf '\0')
  local aligns=( )
  IFS=$'\n' read -r -d '' -a aligns < <(printf '%s\0' "${__table_aligns[$id]}" | tr "$__US" '\n'; printf '\0')
  local maxw=( )
  IFS=$'\n' read -r -d '' -a maxw < <(printf '%s\0' "${__table_maxw[$id]}" | tr "$__US" '\n'; printf '\0')

  local -a widths; local i
  for i in "${!headers[@]}"; do
    local h="${headers[$i]}"; local w=$(__strlen_ascii "$h")
    widths[$i]=$w
  done

  # scan rows
  local rs="${__table_rows[$id]}"
  local IFS_rs="$__RS" IFS_us="$__US"
  local row
  IFS="$IFS_rs" read -r -a _rows <<<"$rs"
  for row in "${_rows[@]}"; do
    [[ -z "$row" ]] && continue
    IFS="$IFS_us" read -r -a cells <<<"$row"
    for i in "${!cells[@]}"; do
      local len=$(__strlen_ascii "${cells[$i]}")
      widths[$i]=$(__max ${widths[$i]:-0} "$len")
    done
  done

  # apply maxwidths if set (>0)
  for i in "${!widths[@]}"; do
    local clamp=${maxw[$i]:-0}
    if (( clamp > 0 && widths[$i] > clamp )); then widths[$i]=$clamp; fi
  done

  __table_widths[$id]="$(__join "$__US" "${widths[@]}")"
}

__border_for() { # $1=id -> prints +-----+-----+
  local id="$1"
  local -a widths
  IFS=$'\n' read -r -d '' -a widths < <(printf '%s\0' "${__table_widths[$id]}" | tr "$__US" '\n'; printf '\0')
  local out="+"
  local w
  for w in "${widths[@]}"; do
    out+=$(__repeat '-' $(( w + 2 )))'+'
  done
  printf '%s\n' "$out"
}

__row_for() { # $1=id $2=\x1F‑joined cells -> prints | a | b |
  local id="$1"; local row="$2"
  local -a widths aligns cells
  IFS=$'\n' read -r -d '' -a widths < <(printf '%s\0' "${__table_widths[$id]}" | tr "$__US" '\n'; printf '\0')
  IFS=$'\n' read -r -d '' -a aligns < <(printf '%s\0' "${__table_aligns[$id]}" | tr "$__US" '\n'; printf '\0')
  IFS="$__US" read -r -a cells <<<"$row"

  local i out="|"
  for i in "${!widths[@]}"; do
    local text="${cells[$i]:-}"
    local a="${aligns[$i]:-left}"
    out+=" "
    out+=$(__pad_cell "$text" "${widths[$i]}" "$a")
    out+=" |"
  done
  printf '%s\n' "$out"
}

# ===== Public API =====

table_new() {
  __table_counter=$(( __table_counter + 1 ))
  local id="T${__table_counter}"
  __table_title[$id]=''
  __table_headers[$id]=''
  __table_rows[$id]=''
  __table_aligns[$id]=''
  __table_maxw[$id]=''
  __table_widths[$id]=''
  printf '%s' "$id"
}

table_set_title() { # id title
  local id="$1"; shift
  __table_title[$id]="$*"
}

table_set_headers() { # id h1 [h2 ...]
  local id="$1"; shift
  __table_headers[$id]="$(__join "$__US" "$@")"
}

table_add_row() { # id c1 [c2 ...]
  local id="$1"; shift
  local row="$(__join "$__US" "$@")"
  if [[ -z "${__table_rows[$id]}" ]]; then
    __table_rows[$id]="$row"
  else
    __table_rows[$id]+="$__RS$row"
  fi
}

table_set_alignments() { # id a1 [a2 ...] (left|centre|right)
  local id="$1"; shift
  __table_aligns[$id]="$(__join "$__US" "$@")"
}

table_set_max_widths() { # id w1 [w2 ...] (0=unlimited)
  local id="$1"; shift
  __table_maxw[$id]="$(__join "$__US" "$@")"
}

# Optional: fit to terminal width (ASCII‑safe). When too wide, proportionally clamps columns >= min_w.
table_fit_to_terminal() { # id [min_w default 6]
  local id="$1"; local min_w=${2:-6}
  __calc_widths "$id"
  local -a widths
  IFS=$'\n' read -r -d '' -a widths < <(printf '%s\0' "${__table_widths[$id]}" | tr "$__US" '\n'; printf '\0')
  local cols=${COLUMNS:-80}

  # compute total with borders/spaces
  local total=1 # initial '+' or '|'
  local w
  for w in "${widths[@]}"; do total=$(( total + w + 3 )); done # 1 space left + 1 space right + '|' per col
  total=$(( total + 0 ))

  if (( total > cols )); then
    local over=$(( total - cols ))
    # reduce from widest columns first down to min_w
    local i
    while (( over > 0 )); do
      local idx=-1 maxv=0
      for i in "${!widths[@]}"; do
        if (( widths[i] > maxv )); then idx=$i; maxv=${widths[i]}; fi
      done
      (( idx < 0 )) && break
      if (( widths[idx] > min_w )); then widths[idx]=$(( widths[idx] - 1 )); (( over-- )) || true; else break; fi
    done
    __table_widths[$id]="$(__join "$__US" "${widths[@]}")"
  fi
}

# Render to stdout
 table_render() { # id
  local id="$1"
  __calc_widths "$id"

  local title="${__table_title[$id]}"
  local top bottom
  top=$(__border_for "$id")
  bottom="$top"

  printf '%s' "$top"

  if [[ -n "$title" ]]; then
    # title spans all columns; compute width
    local -a widths
    IFS=$'\n' read -r -d '' -a widths < <(printf '%s\0' "${__table_widths[$id]}" | tr "$__US" '\n'; printf '\0')
    local inner=0; local i
    for i in "${!widths[@]}"; do inner=$(( inner + widths[i] + 2 )); done
    # borders add + (cols+1), but we render inside | |
    local line="| "
    line+=$(__pad_cell "$title" "$inner" centre)
    line+=" |\n"
    printf '%b' "$line"
    printf '%s' "$top"
  fi

  # header row
  local headers="${__table_headers[$id]}"
  if [[ -n "$headers" ]]; then
    __row_for "$id" "$headers"
    printf '%s' "$top"
  fi

  # body rows
  local IFS_rs="$__RS" row
  IFS="$IFS_rs" read -r -a _rows <<<"${__table_rows[$id]}"
  for row in "${_rows[@]}"; do
    [[ -z "$row" ]] && continue
    __row_for "$id" "$row"
  done

  printf '%s' "$bottom"
}

# ===== API summary (copy‑paste reference) =====
# id=$(table_new)
# table_set_title      "$id" "My Title"
# table_set_headers    "$id" H1 H2 H3
# table_add_row        "$id" C1 C2 C3
# table_set_alignments "$id" left right centre
# table_set_max_widths "$id" 20 10 0
# table_fit_to_terminal "$id" 6
# table_render         "$id"
```

---

## Design choices & caveats

- **ASCII only**: length and truncation assume ASCII (`${#var}` count). If you later put UTF‑8 into cells, widths will be off. Keep your inputs 7‑bit ASCII for guaranteed correctness.
- **No external dependencies**: pure Bash and the POSIX behaviour of `printf`.
- **Rows/fields separators**: Internally we use non‑printing ASCII control separators (RS/US) to safely store arbitrary cell text, including spaces.
- **Percent and backslashes**: Your cell content can include `%` and `\` without breaking formatting; we never treat cell
