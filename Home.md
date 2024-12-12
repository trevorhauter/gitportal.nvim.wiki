Welcome to the gitportal.nvim wiki!

## ꩜ Options
Below is a more thorough explanation of the default options and their possible values than is provided on the [readme](https://github.com/trevorhauter/gitportal.nvim). 

### always_include_current_line
By default, when opening a file in your current browser using either `GitPortal browse` or `gitportal.open_file_in_browser()`, GitPortal will only include the current line in the URL if 

{
    -- Permalink generation | Include current line in URL regardless of current mode
    always_include_current_line = false, -- bool

    -- Branch/commit handling when opening links in neovim
    switch_branch_or_commit_upon_ingestion = "always", -- "always" | "ask_first" | "never"

    -- Browser command
    browser_command = nil, -- Command to open URLs (auto-detected if nil)
}