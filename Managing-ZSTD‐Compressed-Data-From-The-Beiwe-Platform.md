## So what is ZSTD?

[ZSTD is a newer compression technology developed by Meta](https://github.com/facebook/zstd/).
We went through some [pretty extensive testing](https://github.com/onnela-lab/beiwe-backend/blob/main/compression_tests/compression_test.py) and found ZSTD to be the best option for both speed and compression ratio.

In fact, if you are patient, you can recompress data from the Beiwe platform using more aggressive settings to save more space.

## Why am I seeing a `.zip` file?

This `.zip` file is not compressed, it is just a wrapper to allow you to download the data in one request and without using [Mano](https://github.com/onnela-lab/mano), our CLI tool for easy syncing.  If you are downloading many gigabytes of data you should use Mano.

The `.zst` files are compressed individually, they are the raw form we store them in on Beiwe's cloud infrastructure. `.zst` files can only contain one file.  Some day more software will support `.zip` files that use zstd-compression natively (like 7zip), but not today.

## Dude, I just need to decompress it

Mac, PC: Try <a href="https://peazip.github.io/index.html">PeaZip</a>, it is open source, and on Mac and Windows it has an option to enable a context menu (right-click) option to extract from within The Finder/File Explorer.  It _is_ a little Windows-y.

Linux: users on modern Gnome and KDE are will already have OS-level support for `.zst` files.



https://github.com/facebook/zstd/releases/