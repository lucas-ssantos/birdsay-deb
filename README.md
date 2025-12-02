# birdsay 🐦
A tiny cowsay-like command-line toy, but with a small loud bird instead of a cow.  
It prints your message inside a speech bubble and then displays an ASCII art bird — optionally colored.

## Features
- Simple message bubble similar to `cowsay`
- Cute ASCII bird (with its own attitude)
- Random chirp phrases when no message is provided
- Optional color mode (`-c` / `--color`)
- Color mode paints the bird yellow and highlights dots (`.`) in red
- Works with both arguments and piped input

## Usage

### Basic
```bash
birdsay "hello!"
```

### No input, random chirp
```bash
birdsay
```

### With color
```bash
birdsay -c "hello!"
birdsay --color "hello!"
```

### Random chirp with color
```bash
birdsay -c
birdsay --color
```