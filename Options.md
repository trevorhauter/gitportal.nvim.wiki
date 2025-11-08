## ꩜ Options
Below is a more thorough explanation of the default options than what is provided on the [readme](https://github.com/trevorhauter/gitportal.nvim/tree/fix/read-me?tab=readme-ov-file#-options).

Available options and their defaults
```lua
{
    always_include_current_line = false, -- bool

    always_use_commit_hash_in_url = false, -- bool

    browser_command = nil, -- Command to open URLs (auto-detected if nil)

    default_remote = "origin", -- str

    git_provider_map = nil, -- Map of urls to their git providers

    switch_branch_or_commit_upon_ingestion = "always", -- "always" | "ask_first" | "never"
}
```

Example configuration
```lua
{
    always_include_current_line = false,

    always_use_commit_hash_in_url = true,

    browser_command = "firefox", 

    default_remote = "not_origin",

    git_provider_map = {
        -- Key is the remote URL for a given repo
        ["https://github.com/trevorhauter/gitportal.nvim.git"] = {
            -- REQUIRED: The provider the repo uses (lowercase)
            provider = "onedev" 
            -- OPTIONAL: The base of the url used to visit your repo in your browser
            base_url = "https://company.onedev.org/gitportal.nvim"
        }
    }

    switch_branch_or_commit_upon_ingestion = "always",
}
```
### always_include_current_line
* By default, when opening the current file in your browser (using either `:GitPortal browse` or `gitportal.open_file_in_browser()`), GitPortal will only include the highlighted line or line range in the URL if you are in visual mode. However, if `always_include_current_line` is `true`, GitPortal will always include the current line the cursor is on when generating links, regardless of the current mode.

### always_use_commit_hash_in_url
* By default, when opening the current file in your browser (using either `:GitPortal browse` or `gitportal.open_file_in_browser()`), GitPortal will use your current branch or commit to generate your URL. However, if 'always_use_commit_hash_in_url' is 'true', GitPortal will _always_ use the commit hash. This can be beneficial as the links you generate will give a static snapshot of time, and many platforms including github support code snippet previews for these links.

### browser_command
* By default, GitPortal will detect the appropriate command to open a URL in the users default browser. However, if the user wishes to, they can override this and provide their own browser command. This command should be a string.

**Note**: If GitPortal isn't automatically detecting the appropriate command and opening the URL in your default browser, please open an issue!

### default_remote
* By default, GitPortal will assume you want to use the remote `origin` url to determine everything it needs to know to generate URLs and determine the git provider (if unspecified).

### git_provider_map
* By default, GitPortal will try to detect the current git platform in use. In cases where it is not identifiable, like in self hosted instances, the user can specify the git platform in their options. The user can provide a table connecting each remote url to the relevant git provider, with the ability to optionally specify the base url, for circumstances where GitPortal fails to determine it automatically.

```lua
-- example
    git_provider_map = {
        ["git@dev.COMPANY_NAME.com:random_word/random_word_2/REPO.git"] = {
            provider = "gitlab", -- provider name, all lowercase
            base_url = "https://company.com", -- base url, used in git browse
        }
    }            
```

It is important that GitPortal knows what platform it is dealing with because URLs are generated and parsed differently depending on the host.

### switch_branch_or_commit_upon_ingestion
* When you open shareable permalinks directly in Neovim, by default, GitPortal will always switch to the branch/commit specified in the URL. You can set this to `ask_first`, in which case it will prompt you and you can choose to switch or remain on your current branch/commit, or, if it is set to never, it will never switch to the branch/commit specified in the URL.

**Note**: Opening links from other branches or commits while remaining on your current reference may cause the line ranges to fall out of sync.