# Quick Start Guide: Using Neovim with LitTorrent

This guide will get you up and running with Neovim + AI chat functionality for the LitTorrent codebase in 5 minutes.

## Prerequisites

- Neovim 0.9+ installed
- Git
- CMake and C++ compiler (for building)
- GitHub account (for Copilot)

## Option 1: Using CopilotChat.nvim (Recommended)

### Step 1: Install GitHub Copilot

1. Sign up for [GitHub Copilot](https://github.com/features/copilot) if you haven't already
2. Install the base Copilot plugin first:

**Using lazy.nvim:**
```lua
{
  "github/copilot.vim",
}
```

**Using vim-plug:**
```vim
Plug 'github/copilot.vim'
```

3. Restart Neovim and run `:Copilot setup`

### Step 2: Install CopilotChat.nvim

**Using lazy.nvim (add to your lazy.nvim config):**
```lua
{
  "CopilotC-Cpp/CopilotChat.nvim",
  branch = "canary",
  dependencies = {
    { "github/copilot.vim" },
    { "nvim-lua/plenary.nvim" },
  },
  config = function()
    require("CopilotChat").setup {}
  end,
}
```

**Using vim-plug:**
```vim
Plug 'github/copilot.vim'
Plug 'nvim-lua/plenary.nvim'
Plug 'CopilotC-Cpp/CopilotChat.nvim', { 'branch': 'canary' }
```

Then add to your init.lua:
```lua
require("CopilotChat").setup {}
```

### Step 3: Navigate to LitTorrent and Start

```bash
cd /path/to/LitTorrent
nvim
```

In Neovim:
```vim
:CopilotChat
```

### Step 4: Ask Questions About the Codebase

In the chat window, try:

- `@workspace Explain the overall architecture of this BitTorrent client`
- `@workspace How does the BEncoding parser work?`
- `@workspace Show me the flow for downloading a torrent file`
- `@workspace What are the main classes and their responsibilities?`

You can also:
- Open a file and select some code (visual mode)
- Type `:CopilotChatExplain` to get an explanation
- Type `:CopilotChatReview` to get a code review

## Option 2: Using Alternative Chat Plugins

### ChatGPT.nvim

Requires an OpenAI API key.

```lua
{
  "jackMort/ChatGPT.nvim",
  dependencies = {
    "MunifTanjim/nui.nvim",
    "nvim-lua/plenary.nvim",
    "nvim-telescope/telescope.nvim"
  },
  config = function()
    require("chatgpt").setup({
      api_key_cmd = "echo $OPENAI_API_KEY"
    })
  end,
}
```

Usage: `:ChatGPT`

### Codeium (Free Alternative)

```lua
{
  "Exafunction/codeium.vim",
}
```

Usage: `:Codeium Chat`

## Using the Context Files

We've created context files to help the AI understand the codebase:

1. **`.codebase-context.md`** - Overview of project structure and components
2. **`docs/NVIM_SETUP.md`** - Detailed setup instructions

To reference these in your chat:
```
Open the .codebase-context.md file and tell me about the BEncoding component
```

Or open them directly:
```vim
:e .codebase-context.md
```

## Essential Neovim Commands for LitTorrent

### Navigation
- `:Telescope find_files` - Find files in the project
- `:Telescope live_grep` - Search for text across all files
- `gd` - Go to definition (with LSP)
- `gr` - Find references (with LSP)

### With CopilotChat
- `:CopilotChat` - Open chat window
- `:CopilotChatExplain` - Explain selected code
- `:CopilotChatReview` - Review selected code
- `:CopilotChatFix` - Fix issues in selected code
- `:CopilotChatDocs` - Generate documentation
- `:CopilotChatTests` - Generate tests

### Building and Testing
```vim
:!mkdir -p build && cd build && cmake .. && make
:!cd build && ctest
```

## Example Workflow

1. **Start Neovim in the project root:**
   ```bash
   cd /path/to/LitTorrent
   nvim
   ```

2. **Open the context file to understand the project:**
   ```vim
   :e .codebase-context.md
   ```

3. **Start the chat:**
   ```vim
   :CopilotChat
   ```

4. **Ask high-level questions:**
   ```
   @workspace What are the main components of this BitTorrent client?
   ```

5. **Navigate to specific files based on the answer:**
   ```vim
   :e src/LitTorrent/Torrent.cpp
   ```

6. **Select interesting code and ask for explanation:**
   - Enter visual mode: `V`
   - Select lines
   - Type: `:CopilotChatExplain`

7. **Continue exploring based on your questions!**

## Tips for Effective Code Reading

1. **Start broad, then narrow:** Ask about overall architecture before diving into specific functions
2. **Use @workspace liberally:** This gives the AI context about all files
3. **Open related files:** Open multiple files in buffers, then use `@buffers` in chat
4. **Reference context files:** Mention `.codebase-context.md` in your questions
5. **Ask for comparisons:** "How does class X differ from class Y?"
6. **Ask for flow diagrams:** "Explain the data flow when downloading a piece"

## Troubleshooting

### "Copilot not activated"
Run `:Copilot setup` and follow the authentication flow

### "CopilotChat command not found"
Ensure the plugin is installed and you've restarted Neovim after adding to config

### "No workspace context available"
Make sure you started Neovim from the project root directory

### LSP not working
1. Build the project to generate `compile_commands.json`:
   ```bash
   mkdir build && cd build && cmake .. && make
   ```
2. Ensure `clangd` is installed: `sudo apt install clangd` (Ubuntu/Debian)

## Next Steps

- Read the full guide: `docs/NVIM_SETUP.md`
- Check the example config: `docs/init.lua.example`
- Explore the codebase context: `.codebase-context.md`
- Set up LSP for better navigation
- Configure keybindings for faster workflow

## Additional Resources

- [CopilotChat.nvim GitHub](https://github.com/CopilotC-Cpp/CopilotChat.nvim)
- [Neovim Documentation](https://neovim.io/doc/)
- [GitHub Copilot](https://github.com/features/copilot)
