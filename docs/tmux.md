# tmux

Prefix: `C-Space` (`src/.tmux.conf`). Keys below are `<prefix>` then the key.

## Panes

- Split: `|` (side by side), `-` (stacked); also `H`, `V`.
- Move: `h` `j` `k` `l`.
- Resize: arrow (hold the prefix, press the arrow repeatedly); on the Mac: `Alt+arrow`.
- Maximize/restore: `z`.
- Rotate: `{` or `}`.
- Equal sizes: `M-1` (side by side), `M-2` (stacked); `M` = Meta (the Win key on rivendell).

## Windows

- Rename: `,`
- Move to number: `.` then the number.

## Sessions

- Attach: `tmux a -t <name>`; detach: `d`.
- Rename: `$`

## Navigation

- Tree, expanded: `w`; collapsed: `s`.
- Key bindings: `?`

## Misc

- Select text with the mouse: hold `Shift` (mouse mode is on).
- Reload the config: `tmux source-file ~/.tmux.conf`
- vim inside tmux: `Ctrl+PgUp/PgDn` doesn't switch vim tabs; use `gt` / `gT`.
