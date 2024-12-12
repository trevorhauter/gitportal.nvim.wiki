Welcome to the gitportal.nvim wiki!

## ꩜ Options
Below is a more thorough explanation of the default options than what is provided on the [readme](https://github.com/trevorhauter/gitportal.nvim/tree/fix/read-me?tab=readme-ov-file#-options).

Available options 
```lua
{
    always_include_current_line = false, -- bool

    switch_branch_or_commit_upon_ingestion = "always", -- "always" | "ask_first" | "never"

    browser_command = nil, -- Command to open URLs (auto-detected if nil)
}
```
### always_include_current_line
By default, when opening the current file in your browser (using either `:GitPortal browse` or `gitportal.open_file_in_browser()`), GitPortal will only include the highlighted line or line range in the URL if you are in visual mode. However, if `always_include_current_line` is `true`, GitPortal will always include the current line the cursor is on when generating links, regardless of the current mode.

### switch_branch_or_commit_upon_ingestion

### browser_command