# EasyBWT-server-client

A Python implementation of the [Burrows-Wheeler transform](https://en.wikipedia.org/wiki/Burrows%E2%80%93Wheeler_transform) (BWT) for DNA sequences, with a server that computes transformations on request and a command-line client.

The BWT rearranges a sequence so that it can be compressed and searched efficiently, and it is reversible. Read aligners such as BWA and Bowtie are based on it.

## Features

- Computes the BWT of a sequence through its suffix array, and reverses it
- Serves several clients at once, with one process per request
- Reads sequences from the command line, FASTA files or text files
- Checks that the input is valid DNA

| File | Purpose |
|---|---|
| `EasyBWT.py` | Computes and reverses the BWT; can also be used on its own with any alphabetic string |
| `server.py` | Receives requests and returns the results |
| `client.py` | Sends requests from the command line |
| `config.txt` | Host and port of the server |
| `wuhan.fasta` | Example sequence: the SARS-CoV-2 reference genome (29,903 bases) |

## Requirements

Python 3.10 or later and NumPy:

```bash
git clone https://github.com/KevinDelGaudio/EasyBWT-server-client.git
cd EasyBWT-server-client
pip install numpy
```

## Starting the server

```bash
python server.py
```

By default the server listens on `localhost:16384`. To change this, edit `config.txt`, which is created automatically if it is missing:

```
host = localhost
port = 16384
```

To accept connections from other computers, set `host` to the IP address of the server and make sure that the port is open. The connection has no encryption or authentication, so use it only on a network you trust.

## Using the client

```
python client.py <host> <port> <operation> <sequence or file> [-s]
```

| Option | Meaning |
|---|---|
| `-t`, `-transform` | Compute the BWT of a sequence |
| `-r`, `-reverse` | Recover the original sequence from its BWT |
| `-s`, `-save` | Optional: save the result to `output.txt` in the current folder, replacing any existing file |

The arguments must follow this order. `client.py` does not need the other scripts and can run on a different computer.

### Examples

Transform a sequence and save the result:

```console
$ python client.py localhost 16384 -t CAGAGCTCATGAC -s

OUTPUT: CGCGCA#TGTAACA

Output saved in output.txt
```

Reverse it, reading the BWT from the saved file:

```console
$ python client.py localhost 16384 -r output.txt

OUTPUT: CAGAGCTCATGAC#
```

Transform a whole genome from a FASTA file:

```bash
python client.py localhost 16384 -t wuhan.fasta -s
```

On this genome the transform takes several seconds, and reversing it takes longer.

## Notes

- **Input:** only the letters A, C, G and T are accepted, in upper or lower case. Ambiguous bases such as N are rejected.
- **FASTA files:** they must contain a single sequence. The first line is always treated as the header and skipped.
- **Terminator:** the end of the sequence is marked with `#` rather than the usual `$`, which has a special meaning in PowerShell. To change it, edit `terminator` in `EasyBWT.py` and `self.terminator` in `server.py`; it must not be a letter.

## Author

Kevin Del Gaudio
