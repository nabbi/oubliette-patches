# oubliette-patches

unofficial Portage user patches for Gentoo Linux, this repo supplements [oubliette-overlay](https://github.com/nabbi/oubliette-overlay)

## install

```shell
sudo git clone https://github.com/nabbi/oubliette-patches.git /etc/portage/patches
```

## notes

### sys-fs/cryptsetup: duress keyslot

`sys-fs/cryptsetup/cryptsetup-2.8.8-duress-keyslot.patch` adds a LUKS2
duress keyslot: if a passphrase fails to unlock a device but opens an
**unbound keyslot 31**, every keyslot's key material is overwritten and an
ordinary wrong-passphrase error is shown. It does nothing unless slot 31 is
an unbound keyslot. Arm it, and check the duress passphrase without wiping:

```sh
cryptsetup luksAddKey --unbound --key-size 256 --key-slot 31 <device>
cryptsetup open --test-passphrase --key-slot 31 <device>
```

Any `open` without `--key-slot` that reaches slot 31 wipes. Keep a header
backup (`cryptsetup luksHeaderBackup`); it is the only way back.

The directory is unversioned on purpose: a cryptsetup bump the patch no longer
applies to fails to build rather than silently dropping the feature. With
dracut, regenerate the initramfs after updating cryptsetup.

### sys-auth/pam_u2f: manual mode without CBOR parsing of the paste

`sys-auth/pam_u2f/pam_u2f-1.4.1_rc1-manual-raw-authdata.patch` makes
`manual` mode unwrap the pasted authenticator data's CBOR byte-string
header itself and hand the raw bytes to libfido2, so the remote user's
bytes never reach libcbor's `cbor_load()` (PJK/libcbor#418 class). Upstream
PR: Yubico/pam-u2f#396; this copy is the same commit rebased onto the fork
tag the overlay ebuild builds (nabbi/pam-u2f `ship/manual-raw-authdata-1.4.1_rc1`,
04c29ab). The fleet is already covered by the fork's `RLIMIT_AS` guard and
by `dev-libs/libfido2[cbor-hardening]`, and libcbor >= 0.15.0 fixes the
allocation itself (PJK/libcbor#469). This patch is still the only layer that
stops well-formed but oversized pastes from being decoded.
Drop it when the overlay bumps to a fork tag that includes it.

### dev-python/pyzm: name wild animals with SpeciesNet

`dev-python/pyzm/pyzm-2.5.12-speciesnet.patch` adds a `speciesnet` framework to
pyzm. MegaDetector finds the animals and Google's SpeciesNet classifier names
them, both as ONNX models in OpenCV, on the CPU or the GPU. It applies on top of
the patches in the overlay's `pyzm-2.5.12-r3`. Upstream: ZoneMinder/pyzmNg#127.

The models are not included. `export-speciesnet.py` in the same directory
downloads and converts them; its first lines say how to run it. Copy the
result to `/var/lib/zmeventnotification/models/speciesnet/` and add
`"SpeciesNet=speciesnet"` to `models:` in `/etc/zm/pyzm-serve.yml`. The hook's
side is in `docs/guide/detection.rst`, which the patch extends.

`dev-python/pyzm/pyzm-2.5.12-union-merge.patch` goes on top of it. With the
`union` strategy both models box the same animal; `merge_overlap: 0.5` under
`ml_sequence: object: general:` in `/etc/zm/objectconfig.yml` joins the two.
Optional, per camera under `monitors:`: `merge_keep: {dog: [coyote, wolf]}` lets
YOLO's `dog` win where SpeciesNet takes a dog for a coyote. Off by default.

The directory is unversioned on purpose: a pyzm bump the patches no longer
apply to fails to build rather than silently dropping the feature.
