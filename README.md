[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=container_truncator&theme=gruvbox)](https://github.com/cyclone-github/container_truncator/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/container_truncator.svg)](https://github.com/cyclone-github/container_truncator/issues)
[![License](https://img.shields.io/github/license/cyclone-github/container_truncator.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/container_truncator.svg)](https://github.com/cyclone-github/container_truncator/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/container_truncator.svg)](https://pkg.go.dev/github.com/cyclone-github/container_truncator)
[![CI](https://github.com/cyclone-github/container_truncator/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/container_truncator/actions/workflows/deps-ci.yml)

# container_truncator - Cyclone's Container Truncator

A lightweight CLI tool written in pure Go to truncate BestCrypt, TrueCrypt and VeraCrypt container files for password recovery.

Container Truncator extracts the encrypted header from a container and saves it to a separate file without modifying the original container. Truncated TrueCrypt and VeraCrypt containers can then be used with hashcat using the appropriate hash mode.

Tested on Debian Linux and Windows 11.

## Installation

Container Truncator can be compiled from source code using Go.

### Option 1: Download the latest release

Download: https://github.com/cyclone-github/container_truncator/releases/latest

The current release is available as a source code archive.

### Option 2: Install the latest stable release using Go

If you have Go installed, the following command will automatically download, compile and install the latest stable release of Container Truncator.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/container_truncator@latest
```

### Option 3: Install the latest development version using Go

If you want the newest features and improvements before they are officially released, use the following command to download, compile and install Container Truncator directly from the repository's main branch.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/container_truncator@main
```

### Features:

- BestCrypt, TrueCrypt and VeraCrypt container support
- Automatic detection of supported container files in the current directory
- Simple interactive file selection menu
- Automatic header size selection based on container extension
- Saves truncated containers to separate files
- Preserves the original container file
- Checks for existing output files before writing
- Excludes previously truncated files from the selection menu
- Pure Go implementation with no third-party Go module dependencies

### Supported Container Formats:

| Container | File Extension | Truncated Size |
|---|---|---:|
| BestCrypt v8/v9 | .jbc | 4096 bytes |
| TrueCrypt | .tc | 512 bytes |
| VeraCrypt | .vc | 512 bytes |

### Usage Instructions:

1. Run Container Truncator in the directory where your BestCrypt (.jbc), TrueCrypt (.tc) or VeraCrypt (.vc) container files are located.
2. Select the container file from the interactive menu.
3. Container Truncator will extract the header and save it to a new file named `truncate_filename`.
4. The truncated TrueCrypt or VeraCrypt container can now be used with hashcat using the appropriate hash mode.

The original container is not modified. If the output file already exists, the tool will display an error rather than overwrite it.

### Usage Example:

Run Container Truncator:

```bash
./container_truncator.bin
```

Select the container:

```
Select a container file to truncate:
1) truecrypt.tc
```

Enter `1` to select the container.

The following file will be created:

```
truncate_truecrypt.tc
```

Example hashcat command:

```bash
hashcat -m 6211 -a 0 truncate_truecrypt.tc cyclone_hk_v2.txt -r cyclone_250.rule
```

Select the appropriate hashcat mode for your container's encryption and key derivation settings.

### Supported Options:

| Flag | Description |
|---|---|
| -help | Displays help information |
| -version | Displays version information |

Running Container Truncator without any flags opens the interactive container selection menu.

### Compile from source:

If you want the latest features and improvements, you can compile Container Truncator directly from source code.

Requirements:

- Git
- Go (see [go.mod](go.mod) for the minimum required Go version)

Clone the repository:

```bash
git clone https://github.com/cyclone-github/container_truncator.git
cd container_truncator
```

Compile the binary:

```bash
go build -trimpath -ldflags="-s -w" .
```

To compile and install the binary to your Go binary directory:

```bash
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:

- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### Related Projects:

- [wordlist](https://github.com/cyclone-github/wordlist) - Cyclone's wordlist collection, including cyclone_hk_v2
- [rules](https://github.com/cyclone-github/rules) - Cyclone's password cracking rules, including cyclone_250.rule

### References:

- BestCrypt Container Encryption: https://jetico.com/
- TrueCrypt (discontinued): https://truecrypt.sourceforge.net/
- VeraCrypt: https://veracrypt.jp/
- VeraCrypt GitHub: https://github.com/veracrypt/VeraCrypt
- Hashcat: https://hashcat.net/hashcat/

### License:

GNU General Public License v2.0.

See [LICENSE](LICENSE) for licensing information.

If you found Container Truncator to be helpful, please consider giving this repository a star!
