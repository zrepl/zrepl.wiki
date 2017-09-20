Syntax:

* Support: FreeBSD | ZoL | OS X | OpenZFS/Illumos

# Required Features

## `zfs list -o guid,createtxg`

* computing diffs by hard facts instead of naming conventions
* Support: > 10.3 (undocumented) | > 0.6.3 (documented since 0.7) | > 1.6.1 (undocumented) | ?

# Wishlist

## `zfs receive -x all`

* ability to ignore all properties from a snapshot stream
* => zrepl still needs property management, however it will sync them itself
* Support: none | `-x` but not all | ? | ?
