# Setting Up Neovim with AI Chat Plugin for LitTorrent

This guide will help you set up Neovim to read and interact with the entire LitTorrent repository using AI chat plugins.

## Overview

This repository is a C++ BitTorrent client implementation. To effectively navigate and understand the codebase in Neovim with AI assistance, you can use various chat-based AI plugins.

## Recommended Plugins

### 1. CopilotChat.nvim (Recommended)

CopilotChat.nvim provides GitHub Copilot integration with chat functionality directly in Neovim.

**Installation (using lazy.nvim):**

```lua
{
  "CopilotC-Cpp/CopilotChat.nvim",
  branch = "canary",
  dependencies = {
    { "github/copilot.vim" }, -- or zbirenbaum/copilot.lua
    { "nvim-lua/plenary.nvim" }, -- for curl, log wrapper
  },
  opts = {
    debug = false, -- Enable debugging
    -- See Configuration section for more options
  },
}
```

**Basic Configuration:**

```lua
require("CopilotChat").setup {
  model = 'gpt-4', -- GPT model to use
  context = 'buffers', -- Use all buffers as context
  window = {
    layout = 'float', -- 'vertical', 'horizontal', 'float'
    width = 0.8,
    height = 0.8,
  },
  mappings = {
    complete = {
      detail = 'Use @<Tab> or /<Tab> for options.',
      insert = '<Tab>',
    },
    close = {
      normal = 'q',
      insert = '<C-c>'
    },
    reset = {
      normal = '<C-l>',
      insert = '<C-l>'
    },
  },
}
```

**Usage Commands:**

- `:CopilotChat` - Open chat window
- `:CopilotChatExplain` - Explain selected code
- `:CopilotChatReview` - Review selected code
- `:CopilotChatFix` - Fix selected code
- `:CopilotChatOptimize` - Optimize selected code
- `:CopilotChatDocs` - Generate documentation
- `:CopilotChatTests` - Generate tests

**Context Options:**

You can provide the entire repository as context by using:
- `@workspace` - Include workspace files
- `@buffers` - Include all open buffers
- Manual file selection in the chat

### 2. ChatGPT.nvim

Alternative plugin for OpenAI ChatGPT integration.

**Installation (using lazy.nvim):**

```lua
{
  "jackMort/ChatGPT.nvim",
  event = "VeryLazy",
  dependencies = {
    "MunifTanjim/nui.nvim",
    "nvim-lua/plenary.nvim",
    "nvim-telescope/telescope.nvim"
  },
  config = function()
    require("chatgpt").setup({
      api_key_cmd = "pass show openai/api_key",
      -- or set OPENAI_API_KEY environment variable
    })
  end,
}
```

### 3. Codeium Chat

Free alternative with chat capabilities.

**Installation:**

```lua
{
  "Exafunction/codeium.vim",
  event = "BufEnter"
}
```

## Project-Specific Context Files

To help the AI understand the LitTorrent codebase better, we've created a `.codebase-context.md` file that provides an overview of the project structure and architecture.

## Neovim Configuration for C++ Development

For optimal experience with LitTorrent, also configure LSP and other development tools:

```lua
-- LSP setup for C++
require'lspconfig'.clangd.setup{
  cmd = {
    "clangd",
    "--background-index",
    "--compile-commands-dir=build", -- Uses CMake-generated compile_commands.json
    "--header-insertion=never",
  }
}

-- Telescope for file navigation
require('telescope').setup{
  defaults = {
    file_ignore_patterns = {"build/", "%.o", "%.a"},
  }
}
```

## Workflow for Reading the Repository

1. **Start Neovim** in the repository root:
   ```bash
   cd /path/to/LitTorrent
   nvim
   ```

2. **Open the context file** to understand the project:
   ```vim
   :e .codebase-context.md
   ```

3. **Start the chat plugin**:
   ```vim
   :CopilotChat
   ```

4. **Ask questions about the codebase**:
   - "Explain the overall architecture of this BitTorrent client"
   - "How does the BEncoding parser work?"
   - "Show me the file download flow"
   - "What are the main components in this project?"

5. **Use workspace context** to include all files:
   - In the chat, use `@workspace` to reference the entire codebase
   - Or open multiple files in buffers and use `@buffers`

## Tips for Effective Repository Reading

1. **Start with high-level understanding**: Ask about architecture and main components
2. **Dive into specific modules**: Open relevant files and ask detailed questions
3. **Use visual selections**: Select code blocks and use `:CopilotChatExplain` for explanations
4. **Follow the flow**: Start from `main()` and follow the execution path
5. **Refer to the context file**: The `.codebase-context.md` provides a good starting point

## Key Files to Explore

- `src/LitTorrent/*.cpp` - Core BitTorrent implementation
- `include/LitTorrent/*.h` - Public headers
- `src/LitTorrent/BEncoding/` - BEncoding parser (BitTorrent's data format)
- `test/unit_test/` - Unit tests demonstrating usage
- `CMakeLists.txt` - Build configuration

## Building the Project

The AI can help you understand the build process:

```bash
mkdir build && cd build
cmake ..
make
```

The `CMAKE_EXPORT_COMPILE_COMMANDS` is already enabled, which generates `compile_commands.json` for better LSP integration.

## Additional Resources

- [CopilotChat.nvim Documentation](https://github.com/CopilotC-Cpp/CopilotChat.nvim)
- [Neovim LSP Configuration](https://github.com/neovim/nvim-lspconfig)
- [BitTorrent Protocol Specification](http://www.bittorrent.org/beps/bep_0003.html)
