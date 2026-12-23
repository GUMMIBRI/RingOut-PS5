# Soul Calibur 2 (RO) · RingOut 1.1 Beta for PS5

[Installation and upgrades](SETUP.md) · [Source and licenses](SOURCE-NOTICES.md) · [Windows Setup Kit](https://github.com/GUMMIBRI/RingOut-PS5/releases/download/v1.0.0-beta/RingOut-1.0-Beta-Windows-Setup.zip)

The mixer consumes the last available game audio window once and lets the previous window fade when the queue runs dry. Long delays can still cause audible gaps. The Vulkan driver has been updated to RADV 1ba9874f. This unofficial release requires your own US GameCube disc.

## Build the port

Follow [R4-SOURCE.md](R4-SOURCE.md) to check out upstream 9339899231d9cf90282c7b4c17eb1cf0c3c4e14c and apply ringout-r4.patch. Then run the following command from the patched checkout.

```sh
git apply /path/to/audio-1.1.patch
```

Follow [the platform build recipe](platform/BUILD.md) using the updated dependency revisions in SOURCE-NOTICES.md. Build AudioCommon from the patched Mixer.cpp before attesting the host. Use the release libvulkan_radeon.ps5.a from PS5_Mesa 1ba9874f478657ccf6da72ce55f0260164cc0bd0 and SDK b83202be73e930050e00de0f1b4d9ec46c0391bf. The tested driver archive SHA-256 is 6fc63ab289d6ec5ef3b993dcd25d9dbc52a31cc855ec697c0f023a1b66172c95.

The release was linked from the r4-based 8ac6a313 host with the additional optional pacing probes disabled, the patched AudioCommon objects, the updated driver and the release build ID. Startup and error reporting remain enabled. The historical patches and separate preparation tools are retained for reference. Never include player disc data or generated game modules in a public archive.
