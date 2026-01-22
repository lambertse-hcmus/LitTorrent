# LitTorrent

A lightweight BitTorrent client implementation written in C++17.

## Documentation

### Using Neovim with AI Chat

Want to read and explore this repository with Neovim and AI assistance?

- **[Quick Start Guide](docs/QUICKSTART.md)** - Get up and running in 5 minutes
- **[Detailed Setup Guide](docs/NVIM_SETUP.md)** - Complete Neovim + AI chat configuration
- **[Example Config](docs/init.lua.example)** - Sample Neovim configuration
- **[Codebase Context](.codebase-context.md)** - Overview of project structure for AI understanding

### Building the Project

```bash
mkdir build && cd build
cmake ..
make
```

### Running Tests

```bash
cd build
ctest
```

## TBD
- [ ] Support OpenSSL

## Tools

* Simulate the BitTorrent environment 
    * [Deluge](https://transmissionbt.com/) as a BitTorrent client
    * OpenTracker as a BitTorrent tracker (Follow the build step on [Official website](http://erdgeist.org/arts/software/opentracker/))
    * Ubuntu running on two separate VirtualBox instances for testing
