# Linux QQ for Void Linux

Tencent's proprietary QQ desktop client, repackaged locally from its official CDN. This recipe uses the 3.2.36.55123 beta for glibc x86_64 and aarch64. The repository distributes only the Void recipe.

From a directory that contains your official `void-packages` checkout:

```sh
git clone https://github.com/voidlinuxcn/pkg-linuxqq.git
cp -a pkg-linuxqq/srcpkgs/linuxqq void-packages/srcpkgs/
cd void-packages
printf '%s\n' 'XBPS_ALLOW_RESTRICTED=yes' >> etc/conf
./xbps-src pkg linuxqq
sudo xbps-install -R "$PWD/hostdir/binpkgs/nonfree" linuxqq
```

The launcher defaults to native Wayland in Niri so that touch can drag the QQ title bar. An explicit `linuxqq --ozone-platform=x11` selects XWayland for that launch.

Tencent's download page offered stable 3.2.35, but both stable URLs returned HTTP 403 when this recipe was verified. The beta archive SHA-256 values were calculated from the downloaded files, which also matched the Arch AUR linuxqq recipe's SHA-512 values.
