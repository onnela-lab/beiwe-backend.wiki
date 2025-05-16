## So what is ZSTD?

[ZSTD is a newer compression technology developed by Meta](https://github.com/facebook/zstd/).
We went through some [pretty extensive testing](https://github.com/onnela-lab/beiwe-backend/blob/main/compression_tests/compression_test.py) and found ZSTD to be the best option for both speed and compression ratio.

On average and with the settings chosen on the server, it compresses your data down to 1/5th the raw text size, but it can be as good as 1/10th.  In fact, if you are _very_ patient, you can recompress data from the Beiwe platform using more aggressive zstd settings to save even more space, up to 2/3rds the already-compressed size.

## Why am I seeing a `.zip` file?

That `.zip` file is not compressed, it is just a wrapper that allows you to download data in a single request and without using [Mano](https://github.com/onnela-lab/mano), our CLI tool for easy syncing.  If you are downloading many gigabytes of data you should use Mano.

The `.zst` files are compressed individually, they are the raw form we store them in on Beiwe's cloud infrastructure, and have to be that way.

## Dude, I just need to decompress these

Mac, PC: Try [PeaZip](https://peazip.github.io/index.html). It is open source, well known, and on Mac and Windows it has an option to enable a context menu (right-click) option to extract selected files from within The Finder/File Explorer.  You may have better luck [finding a download link here](https://github.com/peazip/PeaZip/releases/) on its GitHub releases page.

Linux: users on modern Gnome and KDE will already have first-class support for `.zst` files, but PeaZip is also Linux-compatible.

## More Mac

There is a handy tool called [The Unarchiver](https://theunarchiver.com/) that I can personally recommend, however it is not open source, and only handles decompression.

There is also [Keka](https://www.keka.io), which is costs money, but handles compression as well as decompression. (it may be based on a port of 7-zip)

Both of these tools are meant as drop-in replacement for the mac os compression utility and integrate trivially.  You should just be able to select many `.zst` files, open them in the tool, and decompress them all.

## More Windows

[7zip](https://www.7-zip.org/download.html) is another option common and open source, though documentation is slightly iffy on whether it supports `.zst` files directly (apologies if it does not, please create an issue if I am wrong).

## The CLI tool

The `zstd` commandline tool is universally available, direct release links can be found [here](https://github.com/facebook/zstd/releases/), but can also be installed via brew on mac, chocolatey on Windows, or from any Linux distribution's package manager.

Usage is extremely simple, here's the contents of the help menu that we care about:

```
  -o OUTPUT                     Write output to a single file, OUTPUT.
  -k, --keep                    Preserve INPUT file(s). [Default] 
  --rm                          Remove INPUT file(s) after successful (de)compression.

  -d, --decompress              Perform decompression.
```

To decompress many files in the current folder you can do `zstd -d *.zst`

To decompress many files in two layers of subfolders, like in the folder contained when you download Beiwe data, you can try `zstd -d */*.zst */*/*.zst`

However, the above may error stating too many arguments were passed in, in which case you can try this incantation:
```
shopt -s globstar nullglob
for file in **/*.zst; do
  zstd -d "$file"
done
```

or this one-liner using the `find` tool:
`find . -type f -name "*.zst" -exec zstd -d {} \;`