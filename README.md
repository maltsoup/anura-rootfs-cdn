# AnuraOS Alpine rootfs (CDN chunks)

16 MiB chunks of the Alpine Linux rootfs used by
[AnuraOS](https://github.com/MercuryWorkshop/anuraOS), split so that
[jsDelivr](https://cdn.jsdelivr.net/gh/maltsoup/anura-rootfs-cdn@main/)
can serve every file (its limit is 20 MB per file).

`rootfs.img` is the concatenation of `chunks/00` through `chunks/63`:

```sh
cat chunks/?? > rootfs.img
```

SHA-256 of the whole image:

```text
6a7e1d1f706c0f91cbb61cd77d5854eed98d29ef1a0766142cf3c0461b9422a7
```

The kernel, initrd and rootfs are a byte-identical copy of
[`maltsoup/anura-rootfs`](https://github.com/maltsoup/anura-rootfs), which
mirrors the images from <https://anura.pro/>. `SHA256SUMS` lists the whole
image, every chunk and both boot files.

The files are served from:

- jsDelivr: `https://cdn.jsdelivr.net/gh/maltsoup/anura-rootfs-cdn@main/`
- raw GitHub: `https://raw.githubusercontent.com/maltsoup/anura-rootfs-cdn/main/`

`config.json` in the site uses jsDelivr first and raw GitHub as the fallback.
