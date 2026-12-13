# MP3 Tag Reader and Editor

A command-line application developed in C to view and edit MP3 file metadata using ID3v2 tags.

## Features

- View MP3 metadata
- Edit title
- Edit artist name
- Edit album name
- Edit year
- Edit genre
- Edit comment
- Display help information
- Validate MP3 file extension
- Handle big-endian to little-endian size conversion
- Update tags using a temporary file

## Technologies Used

- C Programming
- File Handling
- ID3v2 Tag Format
- Command-Line Arguments
- Makefile

## Project Structure

```text
MP3-Tag-Reader-and-Editor/
├── main.c
├── view.c
├── edit.c
├── mp3.h
├── Makefile
├── README.md
└── .gitignore
```

## File Description

| File | Description |
| --- | --- |
| `main.c` | Handles command-line arguments and program flow |
| `view.c` | Reads and displays MP3 tags |
| `edit.c` | Modifies the selected MP3 tag |
| `mp3.h` | Contains function declarations |
| `Makefile` | Automates compilation |

## ID3v2 Frames Used

| Frame ID | Metadata |
| --- | --- |
| `TIT2` | Title |
| `TPE1` | Artist |
| `TALB` | Album |
| `TYER` | Year |
| `TCON` | Genre |
| `COMM` | Comment |

## Compilation

Using GCC:

```bash
gcc main.c view.c edit.c -o mp3editor
```

Using Makefile:

```bash
make
```

## Usage

### Display Help

```bash
./mp3editor -h
```

### View MP3 Tags

```bash
./mp3editor -v sample.mp3
```

### Edit Title

```bash
./mp3editor -e sample.mp3 -t "New Song Title"
```

### Edit Artist

```bash
./mp3editor -e sample.mp3 -a "New Artist"
```

### Edit Album

```bash
./mp3editor -e sample.mp3 -A "New Album"
```

### Edit Year

```bash
./mp3editor -e sample.mp3 -y 2026
```

### Edit Genre

```bash
./mp3editor -e sample.mp3 -g "Pop"
```

### Edit Comment

```bash
./mp3editor -e sample.mp3 -c "My Comment"
```

## Edit Options

| Option | Description |
| --- | --- |
| `-t` | Edit title |
| `-a` | Edit artist |
| `-A` | Edit album |
| `-y` | Edit year |
| `-g` | Edit genre |
| `-c` | Edit comment |

## How It Works

1. The program validates the command-line arguments.
2. It checks whether the input file has an `.mp3` extension.
3. For viewing, it skips the 10-byte ID3 header and reads six metadata frames.
4. Frame sizes stored in big-endian format are converted for processing.
5. For editing, the selected frame is modified and written to a temporary MP3 file.
6. Remaining frames and audio data are copied to the temporary file.
7. The original file is replaced with the updated temporary file.

## Sample Output

```text
---------- MP3 TAG VIEW ----------
Title   : Sample Song
Artist  : Sample Artist
Album   : Sample Album
Year    : 2026
Genre   : Pop
Comment : Sample Comment
```

## Concepts Used

- Binary file handling
- File pointers
- Dynamic memory allocation
- Structures and pointers
- String handling
- Endianness conversion
- Command-line arguments
- Modular programming

## Author

Developed as a C programming project to understand MP3 metadata and ID3v2 tag handling.
