# tmp

## Seraxi Trace archive

The 4.2 GB archive is stored as Git LFS parts. Recreate it with:

```sh
cat Seraxi-Trace-5-559-0.iso.zip.part* > Seraxi-Trace-5-559-0.iso.zip
sha256sum -c Seraxi-Trace-5-559-0.iso.zip.sha256
```